<template>
  <a-tooltip title="将当前对话保存为模板" placement="right">
    <div class="wtc-button" @click="handleSaveTemplate">存为模板</div>
  </a-tooltip>
  <a-tooltip title="导出聊天为JSON文件" placement="right">
    <div class="wtc-button" @click="handleExportChat">导出聊天</div>
  </a-tooltip>
  <a-tooltip title="导入JSON文件为聊天" placement="right">
    <div class="wtc-button">
      <label class="label" for="json">
        导入文件
        <input id="json" type="file" accept=".json" hidden @change="handleImportChat" />
      </label>
    </div>
  </a-tooltip>
  <a-tooltip title="输入JSON文本导入聊天" placement="right">
    <div class="wtc-button" @click="jsonInputModalVisible = true">导入JSON</div>
  </a-tooltip>

  <a-modal v-model:open="jsonInputModalVisible" centered title="导入JSON" :width="500" @ok="handleJsonInputOk" @cancel="jsonInputModalVisible = false">
    <a-textarea v-model:value="jsonInputText" placeholder='请输入JSON，格式：{"chatList": [...]}' :rows="10" style="margin-top: 16px; font-family: monospace;" />
  </a-modal>

  <a-modal v-model:open="addTemplateModalVisible" centered title="保存模板" :width="400" @cancel="handleTemplateCancel"
    @ok="handleTemplateOk">
    <a-form :model="templateState" :label-col="{ style: { width: '80px' } }">
      <a-form-item label="模板标题" style="margin-top:40px;">
        <a-input v-model:value="templateState.templateTitle" placeholder="请输入模板标题" />
      </a-form-item>
    </a-form>
  </a-modal>
</template>

<script setup>
import { reactive, ref } from "vue";
import dayjs from "dayjs";
import FileSaver from 'file-saver'
import { useHtmlToImage } from '@/hooks/useHtmlToImage';
import useStore from "@/store";
import { toast } from "@/utils/feedback";
const { imageUrl, captureHtmlToImage } = useHtmlToImage();
const { useChatStore, useTemplateStore, useUserStore, useSystemStore } = useStore();

// 将当前对话保存为模板
const templateState = reactive({
  templateTitle: "",
})
const addTemplateModalVisible = ref(false);
const handleSaveTemplate = () => {
  templateState.templateTitle = `聊天模板${dayjs().format("YYYY-MM-DD HH:mm:ss")}`
  addTemplateModalVisible.value = true;
}
// 保存模板
const handleTemplateOk = async () => {
  if (!templateState.templateTitle.trim()) {
    toast({
      type: "warning",
      content: "请输入模板标题",
    });
    return;
  }
  const phoneWrap = document.querySelector('.phone-wrap');
  await captureHtmlToImage(phoneWrap);
  useTemplateStore.add({
    title: templateState.templateTitle,
    chatList: useChatStore.chatList,
    snapshot: imageUrl.value,
  });
  addTemplateModalVisible.value = false;
  toast({
    type: "success",
    content: "模板保存成功，请在模板管理栏目查看",
  });
}
// 取消保存
const handleTemplateCancel = () => {
  addTemplateModalVisible.value = false;
}

const handleExportChat = () => {
  const chatList = useChatStore.chatList;
  const jsonObj = {
    chatList,
  }
  const blob = new Blob([JSON.stringify(jsonObj, null, 2)], {
    type: 'application/json'
  })
  FileSaver.saveAs(blob, `聊天记录 - ${dayjs().format('YYYYMMDDHHmmss')}.json`);
}

const handleImportChat = (e) => {
  const file = e.target.files[0]
  if (!file.name.includes('json')) {
    toast({
      type: "warning",
      content: "只能插入json文件",
    });
    return
  }
  const reader = new FileReader()
  reader.readAsText(file)
  reader.onload = async (res) => {
    await applyChatList(res.target.result)
  }
  e.target.value = ''
}

const jsonInputModalVisible = ref(false);
const jsonInputText = ref('');
const handleJsonInputOk = async () => {
  if (!jsonInputText.value.trim()) {
    toast({ type: "warning", content: "请输入JSON内容" });
    return;
  }
  if (await applyChatList(jsonInputText.value)) {
    jsonInputModalVisible.value = false;
    jsonInputText.value = '';
  }
}

// 默认头像
const defaultOwnAvatar = '/own-avatar.jpg';
const defaultOtherAvatar = 'data:image/svg+xml;base64,' + btoa('<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><rect fill="#ccc" width="100" height="100"/><circle cx="50" cy="38" r="18" fill="#fff"/><ellipse cx="50" cy="80" rx="30" ry="22" fill="#fff"/></svg>');

// 获取随机QQ头像（带重试）
const fetchRandomAvatars = async (num) => {
  for (let i = 0; i < 3; i++) {
    try {
      if (i > 0) await new Promise(r => setTimeout(r, 3000));
      const res = await fetch(`/api/qqtx?id=10013290&key=jundaychan&num=${num}`)
      const data = await res.json()
      if (data.code === 200 && data.data?.length) return data.data
    } catch {}
  }
  return []
}

const applyChatList = async (jsonStr) => {
  let parsed;
  try {
    parsed = JSON.parse(jsonStr);
  } catch {
    toast({ type: "warning", content: "JSON解析失败，请检查格式" });
    return false;
  }
  const chatList = parsed.chatList;
  if (!chatList?.length) {
    toast({ type: "warning", content: "JSON格式有问题，需包含非空的chatList数组" });
    return false;
  }
  // 设置聊天标题
  if (parsed.chatTitle) {
    useSystemStore.appearance.chatTitle = parsed.chatTitle;
  }
  // 收集需要头像的other用户（去重）
  const otherUserIds = [...new Set(chatList.filter(c => c.role === 'other').map(c => c.user?.id || 'default-other'))];
  // 获取随机头像
  const avatars = otherUserIds.length ? await fetchRandomAvatars(otherUserIds.length) : [];
  const otherAvatarMap = {};
  otherUserIds.forEach((uid, i) => { otherAvatarMap[uid] = avatars[i % Math.max(avatars.length, 1)] });
  // 当前用户信息
  const ownUser = useUserStore.ownInfo;
  // 补全每条消息的user信息
  chatList.forEach(chat => {
    if (!chat.user) chat.user = {};
    if (chat.role === 'own') {
      if (!chat.user.avatar) chat.user.avatar = ownUser?.avatar || defaultOwnAvatar;
      if (!chat.user.nickname) chat.user.nickname = ownUser?.nickname || '我';
    } else if (chat.role === 'other') {
      const uid = chat.user.id || 'default-other';
      if (!chat.user.avatar) chat.user.avatar = otherAvatarMap[uid] || defaultOtherAvatar;
      if (!chat.user.nickname) chat.user.nickname = '对方';
    }
  });
  useChatStore.chatList = chatList;
  toast({ type: "success", content: "导入成功" });
  return true;
}
</script>