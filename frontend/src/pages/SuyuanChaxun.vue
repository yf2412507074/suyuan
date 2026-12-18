<template>
  <div class="suyuanchaxun sy-yemian">
    <div class="sy-yemiantoubu">
      <div>
        <h2 class="sy-yemianbiaoti">扫码溯源与验真</h2>
        <p class="sy-fubiaoti">输入溯源码查看完整跨境流转时间轴，并核验电子单证真伪</p>
      </div>
    </div>

    <!-- 查询入口 -->
    <el-card class="sy-kapian sy-jianju-shang" shadow="never">
      <div class="chaxunhang">
        <el-input
          v-model="suyuanMa"
          placeholder="输入溯源码，如 FTP-2026-0001"
          clearable
          class="chaxun-shuru"
          :prefix-icon="Search"
          @keyup.enter="chaxun"
          @clear="qingkongJieguo"
        />
        <el-button type="primary" :icon="Search" :loading="chaxunZhong" @click="chaxun">
          查询溯源
        </el-button>
      </div>
    </el-card>

    <template v-if="jieguo">
      <el-alert
        :title="lianZhuangtaiWenben"
        :type="jieguo.lianZhuangtai?.lianYouxiao ? 'success' : 'warning'"
        show-icon
        :closable="false"
        class="sy-jianju-shang sy-jianju-xia"
      />

      <el-row :gutter="16">
        <!-- 商品档案 -->
        <el-col :xs="24" :lg="14">
          <el-card class="sy-kapian xinxi-kapian" shadow="never">
            <template #header>
              <div class="sy-mokuaitoubu">
                <span class="sy-mokuaibiaoti">商品档案</span>
                <el-tag type="primary" effect="light" round class="sy-dengkuan">
                  {{ jieguo.suyuanMa }}
                </el-tag>
              </div>
            </template>

            <el-descriptions :column="2" border>
              <el-descriptions-item label="商品名称">
                {{ jieguo.shangpinXinxi?.shangpinMingcheng || '-' }}
              </el-descriptions-item>
              <el-descriptions-item label="商品编码">
                {{ jieguo.shangpinXinxi?.shangpinBianma || '-' }}
              </el-descriptions-item>
              <el-descriptions-item label="原产地">
                {{ jieguo.shangpinXinxi?.yuanchandi || '-' }}
              </el-descriptions-item>
              <el-descriptions-item label="规格">
                {{ jieguo.shangpinXinxi?.guige || '-' }}
              </el-descriptions-item>
              <el-descriptions-item label="批次号" :span="2">
                {{ jieguo.shangpinXinxi?.piciHao || '-' }}
              </el-descriptions-item>
            </el-descriptions>
          </el-card>
        </el-col>

        <!-- 链上统计 -->
        <el-col :xs="24" :lg="10">
          <el-card class="sy-kapian xinxi-kapian" shadow="never">
            <template #header>
              <span class="sy-mokuaibiaoti">链上统计</span>
            </template>

            <div class="tongjiwangge">
              <div class="tongjixiang">
                <span class="tongji-biaoqian">流转记录</span>
                <span class="tongji-shuzi sy-shuzidenkuan">{{ jieguo.tongji?.zongJiluShu ?? 0 }}</span>
              </div>
              <div class="tongjixiang">
                <span class="tongji-biaoqian">关联单证</span>
                <span class="tongji-shuzi sy-shuzidenkuan">{{ jieguo.tongji?.danzhengShu ?? 0 }}</span>
              </div>
              <div class="tongjixiang">
                <span class="tongji-biaoqian">签名有效</span>
                <span class="tongji-shuzi sy-shuzidenkuan">{{ jieguo.tongji?.yiQianmingShu ?? 0 }}</span>
              </div>
            </div>

            <div class="lianxinxi">
              <div class="lianxinxi-hang">
                <span class="biaoqian">数据来源</span>
                <span>{{ jieguo.lianZhuangtai?.laiyuanMingcheng || '-' }}</span>
              </div>
              <div class="lianxinxi-hang">
                <span class="biaoqian">账本区块数</span>
                <span class="sy-shuzidenkuan">{{ jieguo.lianZhuangtai?.zongQukuaiShu ?? '-' }}</span>
              </div>
              <div v-if="jieguo.lianZhuangtai?.jiaoyanYuanyin" class="lianxinxi-hang yichang">
                <span class="biaoqian">校验说明</span>
                <span>{{ jieguo.lianZhuangtai.jiaoyanYuanyin }}</span>
              </div>
            </div>
          </el-card>
        </el-col>
      </el-row>

      <!-- 流转时间轴 -->
      <el-card class="sy-kapian sy-jianju-shang" shadow="never">
        <template #header>
          <div class="sy-mokuaitoubu">
            <span class="sy-mokuaibiaoti">跨境流转时间轴</span>
            <el-tag effect="light" round type="info">{{ jieguo.shijianzhou?.length || 0 }} 条链上记录</el-tag>
          </div>
        </template>

        <el-timeline v-if="(jieguo.shijianzhou || []).length > 0">
          <el-timeline-item
            v-for="shijian in jieguo.shijianzhou"
            :key="shijian.shijianBianhao + shijian.qukuaiSuoyin"
            :timestamp="syGeshihuaShijian(shijian.shijianchuo)"
            placement="top"
            :type="huoquJiedianLeixing(shijian)"
          >
            <div class="shijianka">
              <div class="shijian-toubu">
                <span class="huanjieming">{{ shijian.huanjieMingcheng || shijian.huanjie || '-' }}</span>
                <el-tag size="small" effect="plain">{{ shijian.jueseMingcheng || shijian.caozuoJuese }}</el-tag>
                <el-tag
                  size="small"
                  :type="qianmingBiaoqianLeixing(shijian)"
                  effect="light"
                  :title="shijian.qianmingShuoming || ''"
                >
                  {{ qianmingBiaoqianWenben(shijian) }}
                </el-tag>
              </div>

              <div class="shijian-hang">
                <span class="biaoqian">发生地点</span>
                <span>{{ shijian.didian || '-' }}</span>
              </div>

              <div v-if="shijian.beizhu" class="shijian-hang">
                <span class="biaoqian">备注</span>
                <span>{{ shijian.beizhu }}</span>
              </div>

              <div v-if="shijian.danzhengHash" class="shijian-hang">
                <span class="biaoqian">关联单证</span>
                <span class="sy-dengkuan haxiwenzi" :title="shijian.danzhengHash">
                  {{ shijian.danzhengMingcheng || '单证' }} · {{ syDuanHaxi(shijian.danzhengHash, 10, 8) }}
                </span>
              </div>

              <div class="shijian-dibu sy-dengkuan">
                区块 #{{ shijian.qukuaiSuoyin }} · {{ syDuanHaxi(shijian.qukuaiHash, 10, 8) }}
                · {{ shijian.shijianBianhao }}
              </div>
            </div>
          </el-timeline-item>
        </el-timeline>
        <el-empty v-else description="该商品暂无上链流转记录" :image-size="80" />
      </el-card>
    </template>

    <el-empty
      v-else
      class="sy-jianju-shang"
      description="输入溯源码后点击查询，展示商品档案与全链流转时间轴"
    />

    <!-- 单证验真 -->
    <el-card class="sy-kapian sy-jianju-shang" shadow="never">
      <template #header>
        <div class="sy-mokuaitoubu">
          <div>
            <div class="sy-mokuaibiaoti">电子单证防伪验真</div>
            <div class="fubiaozhu">上传单证原件，重算 SHA-256 并与链上存证指纹比对</div>
          </div>
          <div>
            <input ref="heyanShuru" type="file" class="yincang-shuru" @change="chuliHeyan" />
            <el-button :icon="Upload" :loading="heyanZhong" @click="heyanShuru?.click()">
              上传待验真文件
            </el-button>
          </div>
        </div>
      </template>

      <div class="heyanhang">
        <el-input
          v-model="heyanSuyuanMa"
          placeholder="可选：限定该溯源码下的单证（留空则全链检索）"
          clearable
          class="heyan-shuru"
        />
      </div>

      <div v-if="heyanJieguo" class="heyan-jieguo">
        <el-alert
          :title="heyanJieguo.xiaoxi"
          :type="heyanJieguo.heyanTongguo ? 'success' : 'error'"
          show-icon
          :closable="false"
        />
        <div class="heyan-xinxi">
          <div class="shijian-hang">
            <span class="biaoqian">待验文件</span>
            <span>{{ heyanJieguo.shangchuanWenjianming || '-' }}</span>
          </div>
          <div class="shijian-hang">
            <span class="biaoqian">文件指纹</span>
            <span class="sy-dengkuan haxiwenzi" :title="heyanJieguo.shangchuanHash">
              {{ syDuanHaxi(heyanJieguo.shangchuanHash, 14, 10) }}
            </span>
          </div>
          <div v-if="(heyanJieguo.pipeiJilu || []).length > 0" class="shijian-hang">
            <span class="biaoqian">命中的链上记录</span>
            <span>{{ heyanJieguo.pipeiJilu.length }} 条（区块 #{{ heyanJieguo.pipeiJilu[0].qukuaiSuoyin }}）</span>
          </div>
          <div v-if="(!heyanJieguo.pipeiJilu || heyanJieguo.pipeiJilu.length === 0) && heyanJieguo.zhuangtai === 'yicuangai' && (heyanJieguo.lianshangDanzhengLiebiao || []).length > 0" class="shijian-hang">
            <span class="biaoqian">链上已存证</span>
            <span class="sy-dengkuan haxiwenzi">
              {{ syDuanHaxi(heyanJieguo.lianshangDanzhengLiebiao[0].danzhengHash, 10, 8) }}
            </span>
          </div>
        </div>
      </div>
    </el-card>
  </div>
</template>

<script setup>
import { computed, ref } from 'vue';
import { ElMessage } from 'element-plus';
import { Search, Upload } from '@element-plus/icons-vue';
import { chaxunSuyuanShijianzhou } from '../api/suyuanApi.js';
import { heyanDanzhengWenjian } from '../api/danzhengApi.js';
import {
  syDuanHaxi,
  syGeshihuaShijian,
} from '../gongju/syGeshihus.js';

const suyuanMa = ref('');
const chaxunZhong = ref(false);
const jieguo = ref(null);
const cuowuXiaoxi = ref('');

const heyanSuyuanMa = ref('');
const heyanShuru = ref(null);
const heyanZhong = ref(false);
const heyanJieguo = ref(null);

// 顶部链状态横幅文案
const lianZhuangtaiWenben = computed(() => {
  const zhuangtai = jieguo.value?.lianZhuangtai;
  if (!zhuangtai) {
    return '溯源结果已返回';
  }
  if (zhuangtai.lianYouxiao) {
    return `整链校验通过 · 数据来源 ${zhuangtai.laiyuanMingcheng || '健康节点'}`;
  }
  return `链校验异常：${zhuangtai.jiaoyanYuanyin || '请检查节点账本'}`;
});

// 查询商品完整溯源时间轴
async function chaxun() {
  const ma = suyuanMa.value.trim();
  if (!ma) {
    ElMessage.warning('请输入要查询的溯源码');
    return;
  }

  chaxunZhong.value = true;
  cuowuXiaoxi.value = '';
  try {
    jieguo.value = await chaxunSuyuanShijianzhou(ma);
  } catch (err) {
    jieguo.value = null;
    cuowuXiaoxi.value = err.message || '查询失败';
    ElMessage.error(cuowuXiaoxi.value);
  } finally {
    chaxunZhong.value = false;
  }
}

function qingkongJieguo() {
  jieguo.value = null;
  cuowuXiaoxi.value = '';
}

// 时间轴节点颜色随签名校验结果变化
function huoquJiedianLeixing(shijian) {
  if (shijian.qianmingYouxiao === true) {
    return 'success';
  }
  if (shijian.qianmingYouxiao === false) {
    return 'danger';
  }
  return 'primary';
}

function qianmingBiaoqianWenben(shijian) {
  if (shijian.qianmingYouxiao === true) {
    return '签名有效';
  }
  if (shijian.qianmingYouxiao === false) {
    return '签名无效';
  }
  return '无签名';
}

function qianmingBiaoqianLeixing(shijian) {
  if (shijian.qianmingYouxiao === true) {
    return 'success';
  }
  if (shijian.qianmingYouxiao === false) {
    return 'danger';
  }
  return 'info';
}

// 上传文件进行单证防伪验真
async function chuliHeyan(shijian) {
  const wenjian = shijian.target.files?.[0];
  if (!wenjian) {
    return;
  }

  heyanZhong.value = true;
  heyanJieguo.value = null;
  try {
    heyanJieguo.value = await heyanDanzhengWenjian(wenjian, heyanSuyuanMa.value);
    if (heyanJieguo.value.heyanTongguo) {
      ElMessage.success('单证验真通过');
    } else {
      ElMessage.warning(heyanJieguo.value.xiaoxi || '单证验真未通过');
    }
  } catch (err) {
    ElMessage.error(err.message || '单证验真失败');
  } finally {
    heyanZhong.value = false;
    shijian.target.value = '';
  }
}
</script>

<style scoped>
.chaxunhang {
  display: flex;
  align-items: center;
  gap: 12px;
}

.chaxun-shuru {
  max-width: 460px;
}

.xinxi-kapian {
  height: 100%;
  margin-bottom: 16px;
}

.fubiaozhu {
  margin-top: 4px;
  font-size: 12px;
  color: var(--sy-cizi);
}

.tongjiwangge {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}

.tongjixiang {
  display: flex;
  flex-direction: column;
  padding: 10px 12px;
  border-radius: 10px;
  background-color: rgba(242, 244, 248, 0.78);
  border: 1px solid rgba(60, 60, 67, 0.05);
}

.tongji-biaoqian {
  font-size: 12px;
  color: var(--sy-cizi);
}

.tongji-shuzi {
  margin-top: 3px;
  font-size: 21px;
  font-weight: 700;
  color: #007aff;
}

.lianxinxi {
  margin-top: 12px;
  padding-top: 10px;
  border-top: 1px solid rgba(60, 60, 67, 0.08);
}

.lianxinxi-hang {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  padding: 5px 0;
  font-size: 12.5px;
  color: var(--sy-zhuzi);
}

.lianxinxi-hang .biaoqian {
  flex-shrink: 0;
  color: var(--sy-cizi);
}

.lianxinxi-hang.yichang {
  color: #d92d20;
}

.shijianka {
  padding: 4px 0 8px;
}

.shijian-toubu {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
}

.huanjieming {
  font-size: 14.5px;
  font-weight: 600;
  color: var(--sy-zhuzi);
}

.shijian-hang {
  display: flex;
  gap: 10px;
  margin-top: 6px;
  font-size: 13px;
  color: var(--sy-zhuzi);
  line-height: 1.5;
}

.shijian-hang .biaoqian {
  flex-shrink: 0;
  min-width: 62px;
  color: var(--sy-cizi);
}

.shijian-dibu {
  margin-top: 8px;
  font-size: 11.5px;
  color: #8e8e93;
}

.haxiwenzi {
  font-size: 12px;
}

.heyanhang {
  margin-bottom: 12px;
}

.heyan-shuru {
  max-width: 460px;
}

.yincang-shuru {
  display: none;
}

.heyan-jieguo {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.heyan-xinxi {
  padding: 10px 12px;
  border-radius: 10px;
  background-color: rgba(242, 244, 248, 0.7);
  border: 1px solid rgba(60, 60, 67, 0.06);
}
</style>
