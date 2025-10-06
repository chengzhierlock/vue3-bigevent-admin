<script setup>
import axios from 'axios'
import { ref } from 'vue'
import { QuillEditor } from '@vueup/vue-quill'
import { Plus } from '@element-plus/icons-vue'
import { baseURL } from '@/utils/request'
// import 'quill/dist/quill.snow.css'
import ChannelSelect from './ChannelSelect.vue'
import {
  artPublishService,
  artGetDataService,
  artEditService
} from '@/api/article'
import { ElMessage } from 'element-plus'
const visibleDrawer = ref(false)
const editorRef = ref(null)

const emit = defineEmits(['success'])

const defaultForm = ref({
  title: '',
  cate_id: '',
  cover_img: '',
  content: '',
  state: ''
})

const imgUrl = ref({ ...defaultForm.value }) //负责图片预览

const formModel = ref({
  //负责图片上传后台
  ...defaultForm.value
})

const onSelectFile = (uploadFile) => {
  imgUrl.value = URL.createObjectURL(uploadFile.raw)
  formModel.value.cover_img = uploadFile.raw
}

const onPublish = async (state) => {
  formModel.value.state = state
  const fd = new FormData()
  for (let key in formModel.value) {
    fd.append(key, formModel.value[key])
  }

  if (formModel.value.id) {
    // 编辑操作
    await artEditService(fd)
    ElMessage.success('修改成功')
    visibleDrawer.value = false
    emit('success', 'edit')
  } else {
    await artPublishService(fd)
    ElMessage.success('添加成功')
    visibleDrawer.value = false
    emit('success', 'add')
  }
}
const open = async (row) => {
  visibleDrawer.value = true
  console.log(row)
  // 回显
  if (row.id) {
    // console.log(row)
    const res = await artGetDataService(row.id)
    console.log(res)
    formModel.value = res.data.data
    imgUrl.value = baseURL + formModel.value.cover_img
    const file = await imageUrlToFile(imgUrl.value, formModel.value.cover_img)
    formModel.value.cover_img = file
  } else {
    // 手动重置
    formModel.value = {
      ...defaultForm.value
    }
    imgUrl.value = ''
    editorRef.value.setHTML('')
    // console.log('添加')
  }
  console.log(row)
}

async function imageUrlToFile(url, fileName) {
  try {
    // 第一步：使用axios获取网络图片数据
    const response = await axios.get(url, { responseType: 'arraybuffer' })
    const imageData = response.data

    // 第二步：将图片数据转换为Blob对象
    const blob = new Blob([imageData], {
      type: response.headers['content-type']
    })

    // 第三步：创建一个新的File对象
    const file = new File([blob], fileName, { type: blob.type })

    return file
  } catch (error) {
    console.error('将图片转换为File对象时发生错误:', error)
    throw error
  }
}

defineExpose({
  open
})
</script>

<template>
  <el-drawer
    v-model="visibleDrawer"
    :title="formModel.id ? '编辑文章' : '添加文章'"
    direction="rtl"
    size="50%"
  >
    <!-- 发表文章表单 -->
    <el-form :model="formModel" ref="formRef" label-width="100px">
      <el-form-item label="文章标题" prop="title">
        <el-input v-model="formModel.title" placeholder="请输入标题"></el-input>
      </el-form-item>
      <el-form-item label="文章分类" prop="cate_id">
        <channel-select
          v-model="formModel.cate_id"
          width="100%"
        ></channel-select>
      </el-form-item>
      <el-form-item label="文章封面" prop="cover_img">
        <el-upload
          class="avatar-uploader"
          :show-file-list="false"
          :auto-upload="false"
          :on-change="onSelectFile"
        >
          <img v-if="imgUrl" :src="imgUrl" class="avatar" />
          <el-icon v-else class="avatar-uploader-icon"><Plus /></el-icon>
        </el-upload>
      </el-form-item>
      <el-form-item label="文章内容" prop="content">
        <div class="editor">
          <quill-editor
            ref="editorRef"
            theme="snow"
            v-model:content="formModel.content"
            content-type="html"
          ></quill-editor>
        </div>
      </el-form-item>
      <el-form-item>
        <el-button @click="onPublish('已发布')" type="primary">发布</el-button>
        <el-button @click="onPublish('草稿')" type="info">草稿</el-button>
      </el-form-item>
    </el-form>
  </el-drawer>
</template>

<style lang="scss" scoped>
.avatar-uploader {
  :deep() {
    .avatar {
      width: 178px;
      height: 178px;
      display: block;
      object-fit: cover; // 避免图片拉伸变形
    }
    .el-upload {
      border: 1px dashed var(--el-border-color);
      border-radius: 6px;
      cursor: pointer;
      position: relative;
      overflow: hidden;
      transition: var(--el-transition-duration-fast);
    }
    .el-upload:hover {
      border-color: var(--el-color-primary);
    }
    .el-icon.avatar-uploader-icon {
      font-size: 28px;
      color: #8c939d;
      width: 178px;
      height: 178px;
      text-align: center;
      line-height: 178px; // 图标垂直居中
    }
  }
}

// 富文本编辑器样式修复
.editor {
  width: 100%;
  min-height: 350px; // 固定编辑器容器高度
  box-sizing: border-box;
  margin-top: 8px;

  // 修复Quill编辑器基础样式（模拟snow主题核心样式）
  :deep() {
    // 编辑器外层容器
    .ql-container {
      width: 100%;
      height: calc(100% - 42px); // 减去工具栏高度，避免溢出
      min-height: 300px;
      border: 1px solid var(--el-border-color) !important;
      border-radius: 4px;
      box-sizing: border-box;
      font-size: 14px;
      line-height: 1.5;
    }

    // 编辑器内容区域
    .ql-editor {
      min-height: 300px;
      padding: 12px 16px;
      box-sizing: border-box;
      outline: none;

      // 修复文本格式样式
      p {
        margin: 0 0 12px;
      }
      h1,
      h2,
      h3,
      h4,
      h5,
      h6 {
        margin: 16px 0;
        font-weight: 600;
      }
      ul,
      ol {
        margin: 0 0 12px 24px;
        padding: 0;
      }
      blockquote {
        border-left: 4px solid #eee;
        padding: 0 12px;
        margin: 0 0 12px;
        color: #666;
      }
      code {
        background: #f5f5f5;
        padding: 2px 4px;
        border-radius: 4px;
        font-family: monospace;
      }
    }

    // 工具栏样式
    .ql-toolbar {
      border: 1px solid var(--el-border-color) !important;
      border-bottom: none !important;
      border-radius: 4px 4px 0 0;
      padding: 8px 12px;
      box-sizing: border-box;
      background: #fafafa;

      // 工具栏按钮样式
      .ql-formats {
        margin-right: 16px;
        display: inline-flex;
        align-items: center;
      }
      button.ql-toolbar-button {
        width: 24px;
        height: 24px;
        padding: 0;
        margin: 0 4px;
        border: none;
        background: transparent;
        cursor: pointer;
        color: #666;
        transition: color 0.2s;

        &:hover {
          color: var(--el-color-primary);
        }
        &.ql-active {
          color: var(--el-color-primary);
        }
      }
      .ql-picker {
        margin: 0 4px;
        color: #666;

        &:hover {
          color: var(--el-color-primary);
        }
        .ql-picker-label {
          padding: 2px 8px;
          cursor: pointer;
        }
        .ql-picker-options {
          border: 1px solid var(--el-border-color);
          border-radius: 4px;
          background: #fff;
          box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
        }
      }
    }
  }
}

// 修复表单项间距
.el-form-item {
  margin-bottom: 20px; // 增加表单项之间的间距，避免拥挤
}
</style>
