<template>
  <div class="liuzhuanluru sy-yemian">
    <div class="sy-yemiantoubu">
      <div>
        <h2 class="sy-yemianbiaoti">跨境流转与存证</h2>
        <p class="sy-fubiaoti">商品建档 → 电子单证存证 → 角色签名流转上链</p>
      </div>
      <el-button :icon="Refresh" :loading="jiazaiZhong" @click="jiazaiShuju()">刷新数据</el-button>
    </div>

    <el-row :gutter="16" class="sy-jianju-shang">
      <!-- 商品批次建档 -->
      <el-col :xs="24" :lg="10" class="liekuai">
        <el-card class="sy-kapian" shadow="never">
          <template #header>
            <div class="sy-mokuaitoubu">
              <span class="sy-mokuaibiaoti">① 商品批次建档</span>
              <span class="fuzhuwenzi">溯源码留空将自动生成</span>
            </div>
          </template>

          <el-form label-position="top" :model="shangpinBiaodan" @submit.prevent>
            <el-form-item label="商品编码" required>
              <el-input v-model="shangpinBiaodan.shangpinBianma" placeholder="如 SKU-AU-0001" clearable />
            </el-form-item>
            <el-form-item label="商品名称" required>
              <el-input v-model="shangpinBiaodan.shangpinMingcheng" placeholder="如 澳洲冷链牛肉" clearable />
            </el-form-item>
            <el-row :gutter="12">
              <el-col :span="12">
                <el-form-item label="原产地">
                  <el-input v-model="shangpinBiaodan.yuanchandi" placeholder="如 澳大利亚" clearable />
                </el-form-item>
              </el-col>
              <el-col :span="12">
                <el-form-item label="规格">
                  <el-input v-model="shangpinBiaodan.guige" placeholder="如 20kg/箱" clearable />
                </el-form-item>
              </el-col>
            </el-row>
            <el-row :gutter="12">
              <el-col :span="12">
                <el-form-item label="批次号">
                  <el-input v-model="shangpinBiaodan.piciHao" placeholder="如 BATCH-2026-01" clearable />
                </el-form-item>
              </el-col>
              <el-col :span="12">
                <el-form-item label="指定溯源码（可选）">
                  <el-input v-model="shangpinBiaodan.suyuanMa" placeholder="留空自动生成" clearable />
                </el-form-item>
              </el-col>
            </el-row>

            <el-button type="primary" class="quankuan" :loading="jiandangZhong" @click="tijiaoShangpin">
              登记商品批次
            </el-button>
          </el-form>
        </el-card>
      </el-col>

      <!-- 流转事件上链 -->
      <el-col :xs="24" :lg="14" class="liekuai">
        <el-card class="sy-kapian" shadow="never">
          <template #header>
            <div class="sy-mokuaitoubu">
              <span class="sy-mokuaibiaoti">② 流转事件签名上链</span>
              <el-tag effect="light" round type="info">Ed25519 角色签名</el-tag>
            </div>
          </template>

          <el-form label-position="top" :model="liuzhuanBiaodan" @submit.prevent>
            <el-form-item label="关联商品" required>
              <el-select
                v-model="liuzhuanBiaodan.suyuanMa"
                filterable
                clearable
                placeholder="选择已建档的溯源码"
                class="quankuan"
              >
                <el-option
                  v-for="sp in shangpinLiebiao"
                  :key="sp.suyuanMa"
                  :label="`${sp.suyuanMa} · ${sp.shangpinMingcheng}`"
                  :value="sp.suyuanMa"
                />
              </el-select>
            </el-form-item>

            <el-row :gutter="12">
              <el-col :span="12">
                <el-form-item label="操作角色" required>
                  <el-select v-model="liuzhuanBiaodan.caozuoJuese" class="quankuan">
                    <el-option
                      v-for="js in jueseXuanxiangLiebiao"
                      :key="js.juese"
                      :label="js.mingcheng"
                      :value="js.juese"
                    />
                  </el-select>
                </el-form-item>
              </el-col>
              <el-col :span="12">
                <el-form-item label="流转环节" required>
                  <el-select v-model="liuzhuanBiaodan.huanjie" class="quankuan">
                    <el-option
                      v-for="hj in keyongHuanjieXuanxiang"
                      :key="hj.value"
                      :label="hj.label"
                      :value="hj.value"
                    />
                  </el-select>
                </el-form-item>
              </el-col>
            </el-row>

            <el-form-item label="发生地点" required>
              <el-input v-model="liuzhuanBiaodan.didian" placeholder="如 海口自贸港保税仓库" clearable />
            </el-form-item>

            <el-form-item label="关联电子单证（可选）">
              <el-select
                v-model="liuzhuanBiaodan.danzhengBianhao"
                clearable
                placeholder="选择已存证单证，自动携带 SHA-256 指纹"
                class="quankuan"
              >
                <el-option
                  v-for="dz in danzhengLiebiao"
                  :key="dz.danzhengBianhao"
                  :label="`${dz.danzhengMingcheng} · ${syDuanHaxi(dz.danzhengHash, 8, 6)}`"
                  :value="dz.danzhengBianhao"
                />
              </el-select>
            </el-form-item>

            <el-form-item label="备注">
              <el-input
                v-model="liuzhuanBiaodan.beizhu"
                type="textarea"
                :rows="2"
                maxlength="120"
                show-word-limit
                placeholder="补充说明，如温度记录、封条号等"
              />
            </el-form-item>

            <el-button type="primary" class="quankuan" :loading="tijiaoZhong" @click="tijiaoLiuzhuan">
              角色签名并上链
            </el-button>
          </el-form>
        </el-card>
      </el-col>
    </el-row>

    <!-- 电子单证存证 -->
    <el-card class="sy-kapian sy-jianju-shang" shadow="never">
      <template #header>
        <div class="sy-mokuaitoubu">
          <div>
            <div class="sy-mokuaibiaoti">③ 电子单证存证</div>
            <div class="fubiaozhu">原件存链下 uploads/，SHA-256 指纹可随流转事件上链</div>
          </div>
          <div>
            <input ref="wenjianShuru" type="file" class="yincang-shuru" @change="chuliShangchuan" />
            <el-button :icon="Upload" :loading="shangchuanZhong" @click="wenjianShuru?.click()">
              上传单证原件
            </el-button>
          </div>
        </div>
      </template>

      <el-table :data="danzhengLiebiao" stripe max-height="260">
        <el-table-column prop="danzhengMingcheng" label="单证名称" min-width="180" show-overflow-tooltip />
        <el-table-column label="SHA-256 指纹" min-width="190">
          <template #default="{ row }">
            <span class="sy-dengkuan haxiwenzi" :title="row.danzhengHash">
              {{ syDuanHaxi(row.danzhengHash, 12, 8) }}
            </span>
          </template>
        </el-table-column>
        <el-table-column label="大小" width="100">
          <template #default="{ row }">{{ syGeshihuaWenjianDaxiao(row.wenjianDaxiao) }}</template>
        </el-table-column>
        <el-table-column label="上传时间" width="170">
          <template #default="{ row }">{{ syGeshihuaShijian(row.shangchuanShijian) }}</template>
        </el-table-column>
        <el-table-column label="操作" width="90" align="center">
          <template #default="{ row }">
            <el-link type="primary" :href="pinjieXiazaiDizhi(row.danzhengBianhao)" target="_blank">
              下载
            </el-link>
          </template>
        </el-table-column>
        <template #empty>
          <el-empty description="暂无单证，点击右上角上传原件" :image-size="70" />
        </template>
      </el-table>
    </el-card>

    <!-- 商品批次档案 -->
    <el-card class="sy-kapian sy-jianju-shang" shadow="never">
      <template #header>
        <div class="sy-mokuaitoubu">
          <div class="sy-mokuaibiaoti">商品批次档案</div>
          <div class="sousuoqu">
            <el-input
              v-model="sousuoGuanjianci"
              placeholder="按溯源码筛选"
              clearable
              class="sousuo-shuru"
              @keyup.enter="chaxunShangpin"
              @clear="chaxunShangpin"
            />
            <el-button :icon="Search" @click="chaxunShangpin">查询</el-button>
          </div>
        </div>
      </template>

      <el-table :data="shangpinLiebiao" stripe max-height="300">
        <el-table-column prop="suyuanMa" label="溯源码" width="150">
          <template #default="{ row }">
            <span class="sy-dengkuan suyuanma">{{ row.suyuanMa }}</span>
          </template>
        </el-table-column>
        <el-table-column prop="shangpinBianma" label="商品编码" min-width="130" show-overflow-tooltip />
        <el-table-column prop="shangpinMingcheng" label="商品名称" min-width="150" show-overflow-tooltip />
        <el-table-column prop="yuanchandi" label="原产地" min-width="120" show-overflow-tooltip />
        <el-table-column prop="guige" label="规格" min-width="110" show-overflow-tooltip />
        <el-table-column prop="piciHao" label="批次号" min-width="130" show-overflow-tooltip />
        <el-table-column label="建档时间" width="170">
          <template #default="{ row }">{{ syGeshihuaShijian(row.chuangjianShijian) }}</template>
        </el-table-column>
        <template #empty>
          <el-empty description="暂无商品档案，请先在左侧登记" :image-size="70" />
        </template>
      </el-table>
    </el-card>
  </div>
</template>

<script setup>
import { computed, onMounted, reactive, ref, watch } from 'vue';
import { ElMessage } from 'element-plus';
import { Refresh, Search, Upload } from '@element-plus/icons-vue';
import { huoquShangpinLiebiao, chuangjianShangpinDangan } from '../api/shangpinApi.js';
import { tijiaoSuyuanShijian } from '../api/suyuanApi.js';
import {
  huoquDanzhengLiebiao,
  shangchuanDanzhengWenjian,
  pinjieXiazaiDizhi,
} from '../api/danzhengApi.js';
import { jueseXuanxiangLiebiao, huanjieMingchengZidian } from '../peizhi/jueseZidian.js';
import {
  syDuanHaxi,
  syGeshihuaShijian,
  syGeshihuaWenjianDaxiao,
} from '../gongju/syGeshihus.js';

const jiazaiZhong = ref(false);
const jiandangZhong = ref(false);
const tijiaoZhong = ref(false);
const shangchuanZhong = ref(false);
const sousuoGuanjianci = ref('');
const wenjianShuru = ref(null);

const shangpinLiebiao = ref([]);
const danzhengLiebiao = ref([]);

const shangpinBiaodan = reactive({
  shangpinBianma: '',
  shangpinMingcheng: '',
  yuanchandi: '',
  guige: '',
  piciHao: '',
  suyuanMa: '',
});

const liuzhuanBiaodan = reactive({
  suyuanMa: '',
  caozuoJuese: 'gongyingshang',
  huanjie: 'chuchang_beian',
  didian: '澳大利亚墨尔本工厂',
  danzhengBianhao: '',
  beizhu: '',
});

// 当前角色可提交的环节选项
const keyongHuanjieXuanxiang = computed(() => {
  const juese = jueseXuanxiangLiebiao.find((xiang) => xiang.juese === liuzhuanBiaodan.caozuoJuese);
  if (!juese) {
    return [];
  }
  return juese.yunxuHuanjie.map((huanjie) => ({
    value: huanjie,
    label: huanjieMingchengZidian[huanjie] || huanjie,
  }));
});

// 切换角色时重置环节与默认地点，避免越权提交
watch(
  () => liuzhuanBiaodan.caozuoJuese,
  (xinJuese) => {
    const juese = jueseXuanxiangLiebiao.find((xiang) => xiang.juese === xinJuese);
    if (!juese) {
      return;
    }
    liuzhuanBiaodan.huanjie = juese.yunxuHuanjie[0];
    liuzhuanBiaodan.didian = juese.morenDidian;
  }
);

// 加载商品档案与单证列表
async function jiazaiShuju(guanjianci = '') {
  jiazaiZhong.value = true;
  try {
    const [shangpinJieguo, danzhengJieguo] = await Promise.allSettled([
      huoquShangpinLiebiao(guanjianci),
      huoquDanzhengLiebiao(),
    ]);

    if (shangpinJieguo.status === 'fulfilled') {
      shangpinLiebiao.value = shangpinJieguo.value.shuju || [];
    } else {
      ElMessage.error(shangpinJieguo.reason?.message || '加载商品档案失败');
    }

    if (danzhengJieguo.status === 'fulfilled') {
      danzhengLiebiao.value = danzhengJieguo.value.shuju || [];
    } else {
      ElMessage.error(danzhengJieguo.reason?.message || '加载单证列表失败');
    }
  } finally {
    jiazaiZhong.value = false;
  }
}

// 登记商品批次
async function tijiaoShangpin() {
  if (!shangpinBiaodan.shangpinBianma.trim() || !shangpinBiaodan.shangpinMingcheng.trim()) {
    ElMessage.warning('商品编码与商品名称为必填项');
    return;
  }

  jiandangZhong.value = true;
  try {
    const jieguo = await chuangjianShangpinDangan({
      shangpinBianma: shangpinBiaodan.shangpinBianma.trim(),
      shangpinMingcheng: shangpinBiaodan.shangpinMingcheng.trim(),
      yuanchandi: shangpinBiaodan.yuanchandi.trim(),
      guige: shangpinBiaodan.guige.trim(),
      piciHao: shangpinBiaodan.piciHao.trim(),
      suyuanMa: shangpinBiaodan.suyuanMa.trim(),
    });
    ElMessage.success(`建档成功，溯源码：${jieguo.shuju?.suyuanMa || '-'}`);

    shangpinBiaodan.shangpinBianma = '';
    shangpinBiaodan.shangpinMingcheng = '';
    shangpinBiaodan.yuanchandi = '';
    shangpinBiaodan.guige = '';
    shangpinBiaodan.piciHao = '';
    shangpinBiaodan.suyuanMa = '';

    await jiazaiShuju(sousuoGuanjianci.value);
  } catch (err) {
    ElMessage.error(err.message || '商品建档失败');
  } finally {
    jiandangZhong.value = false;
  }
}

// 提交流转事件（后端自动签名并路由上链）
async function tijiaoLiuzhuan() {
  if (!liuzhuanBiaodan.suyuanMa) {
    ElMessage.warning('请先选择关联商品');
    return;
  }
  if (!liuzhuanBiaodan.huanjie || !liuzhuanBiaodan.didian.trim()) {
    ElMessage.warning('流转环节与发生地点为必填项');
    return;
  }

  const guanlianDanzheng = danzhengLiebiao.value.find(
    (xiang) => xiang.danzhengBianhao === liuzhuanBiaodan.danzhengBianhao
  );

  tijiaoZhong.value = true;
  try {
    const jieguo = await tijiaoSuyuanShijian({
      suyuanMa: liuzhuanBiaodan.suyuanMa,
      caozuoJuese: liuzhuanBiaodan.caozuoJuese,
      huanjie: liuzhuanBiaodan.huanjie,
      didian: liuzhuanBiaodan.didian.trim(),
      beizhu: liuzhuanBiaodan.beizhu.trim(),
      danzhengMingcheng: guanlianDanzheng?.danzhengMingcheng || '',
      danzhengHash: guanlianDanzheng?.danzhengHash || '',
    });

    ElMessage.success(
      `上链成功 · 区块 #${jieguo.qukuai?.index ?? '-'} · ${jieguo.shanglianJiedian || ''}`
    );
    liuzhuanBiaodan.beizhu = '';
    liuzhuanBiaodan.danzhengBianhao = '';
  } catch (err) {
    ElMessage.error(err.message || '流转事件上链失败');
  } finally {
    tijiaoZhong.value = false;
  }
}

// 上传单证原件（链下存原件并返回 SHA-256 指纹）
async function chuliShangchuan(shijian) {
  const wenjian = shijian.target.files?.[0];
  if (!wenjian) {
    return;
  }

  shangchuanZhong.value = true;
  try {
    const jieguo = await shangchuanDanzhengWenjian(wenjian);
    ElMessage.success(`单证已存证：${jieguo.shuju?.danzhengMingcheng || wenjian.name}`);
    await jiazaiShuju(sousuoGuanjianci.value);
  } catch (err) {
    ElMessage.error(err.message || '单证上传失败');
  } finally {
    shangchuanZhong.value = false;
    shijian.target.value = '';
  }
}

// 按溯源码筛选商品档案
async function chaxunShangpin() {
  await jiazaiShuju(sousuoGuanjianci.value);
}

onMounted(() => {
  jiazaiShuju();
});
</script>

<style scoped>
.liekuai {
  margin-bottom: 16px;
}

.fuzhuwenzi,
.fubiaozhu {
  font-size: 12px;
  color: var(--sy-cizi);
}

.fubiaozhu {
  margin-top: 4px;
}

.quankuan {
  width: 100%;
}

.yincang-shuru {
  display: none;
}

.sousuoqu {
  display: flex;
  align-items: center;
  gap: 8px;
}

.sousuo-shuru {
  width: 220px;
}

.haxiwenzi {
  font-size: 12px;
  color: var(--sy-zhuzi);
}

.suyuanma {
  font-weight: 600;
  color: #007aff;
}

.liuzhuanluru :deep(.el-form-item) {
  margin-bottom: 14px;
}
</style>
