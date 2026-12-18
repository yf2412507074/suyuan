<template>
  <el-card class="sy-kapian sy-kapian-man qukuailiulanqi" shadow="never" v-loading="jiazaiZhong">
    <template #header>
      <div class="sy-mokuaitoubu">
        <div>
          <div class="sy-mokuaibiaoti">区块链账本浏览器</div>
          <div class="fubiaozhu">
            数据来源：{{ laiyuanMingcheng || '暂无可用节点' }} · 共 {{ qukuaiLiebiao.length }} 个区块
          </div>
        </div>
        <el-tag :type="lianYouxiao ? 'success' : 'danger'" effect="light" round>
          {{ lianYouxiao ? '整链校验通过' : '整链校验异常' }}
        </el-tag>
      </div>
    </template>

    <el-table
      :data="qukuaiLiebiao"
      class="sy-biaoge-man"
      row-key="index"
      stripe
      height="100%"
    >
      <el-table-column type="expand">
        <template #default="{ row }">
          <div class="zhankai-qu">
            <div class="zhankai-biaoqian">区块原始数据（data）</div>
            <pre class="zhankai-neirong sy-dengkuan">{{ zhankaiYuanshiShuju(row) }}</pre>
          </div>
        </template>
      </el-table-column>
      <el-table-column prop="index" label="块高" width="86" align="center">
        <template #default="{ row }">
          <span class="kuaigao sy-shuzidenkuan">#{{ row.index }}</span>
        </template>
      </el-table-column>
      <el-table-column label="出块时间" width="170">
        <template #default="{ row }">
          <span class="shijianwenzi">{{ syGeshihuaShijian(row.timestamp) }}</span>
        </template>
      </el-table-column>
      <el-table-column label="区块数据摘要" min-width="220" show-overflow-tooltip>
        <template #default="{ row }">
          {{ zhaiyaoWenben(row.data) }}
        </template>
      </el-table-column>
      <el-table-column label="当前哈希" min-width="170">
        <template #default="{ row }">
          <span class="sy-dengkuan haxiwenzi" :title="row.hash">{{ syDuanHaxi(row.hash, 10, 8) }}</span>
        </template>
      </el-table-column>
      <el-table-column label="前块哈希" min-width="150">
        <template #default="{ row }">
          <span class="sy-dengkuan haxiwenzi" :title="row.previousHash">
            {{ syDuanHaxi(row.previousHash, 8, 6) }}
          </span>
        </template>
      </el-table-column>
    </el-table>
  </el-card>
</template>

<script setup>
import { syDuanHaxi, syGeshihuaShijian } from '../../gongju/syGeshihus.js';

defineProps({
  qukuaiLiebiao: {
    type: Array,
    default: () => [],
  },
  laiyuanMingcheng: {
    type: String,
    default: '',
  },
  lianYouxiao: {
    type: Boolean,
    default: true,
  },
  jiazaiZhong: {
    type: Boolean,
    default: false,
  },
});

// 生成表格中的区块数据摘要
function zhaiyaoWenben(data) {
  if (data === undefined || data === null || data === '') {
    return '-';
  }
  if (typeof data === 'string') {
    return data;
  }
  const bufen = [data.shangpinMingcheng, data.huanjieMingcheng].filter(Boolean);
  if (bufen.length > 0) {
    return bufen.join(' · ');
  }
  if (data.suyuanMa) {
    return data.suyuanMa;
  }
  return JSON.stringify(data);
}

// 展开行展示完整 JSON
function zhankaiYuanshiShuju(qukuai) {
  if (qukuai?.data === undefined) {
    return '-';
  }
  if (typeof qukuai.data === 'string') {
    return qukuai.data;
  }
  return JSON.stringify(qukuai.data, null, 2);
}
</script>

<style scoped>
.qukuailiulanqi {
  margin-bottom: 16px;
}

.qukuailiulanqi :deep(.el-card__body) {
  display: flex;
  flex-direction: column;
  flex: 1;
}

.fubiaozhu {
  margin-top: 4px;
  font-size: 12px;
  color: var(--sy-cizi);
}

.kuaigao {
  font-weight: 700;
  color: #007aff;
}

.shijianwenzi {
  font-size: 12.5px;
  color: var(--sy-cizi);
}

.haxihang {
  font-size: 12px;
}

.haxiwenzi {
  font-size: 12px;
  color: var(--sy-zhuzi);
}

.zhankai-qu {
  padding: 6px 16px 12px 48px;
}

.zhankai-biaoqian {
  margin-bottom: 6px;
  font-size: 12px;
  font-weight: 600;
  color: var(--sy-cizi);
}

.zhankai-neirong {
  margin: 0;
  padding: 12px 14px;
  max-height: 260px;
  overflow: auto;
  border-radius: 10px;
  background-color: rgba(242, 244, 248, 0.85);
  border: 1px solid rgba(60, 60, 67, 0.08);
  font-size: 12px;
  line-height: 1.6;
  white-space: pre-wrap;
  word-break: break-all;
}
</style>
