<script setup lang="ts">
import { computed, ref } from "vue";
import {
  message,
  type TableColumnsType,
  type TablePaginationConfig,
} from "antdv-next";
import {
  orderRecords,
  type OrderRecord,
  type OrderStatus,
} from "./mock/tableData";
import { Popconfirm as AntdPropconfirm } from "ant-design-vue";

const currentPage = ref(1);
const pageSize = ref(8);
const tableData = ref<OrderRecord[]>([...orderRecords]);

const columns: TableColumnsType<OrderRecord> = [
  {
    title: "订单号",
    dataIndex: "orderNo",
    width: 140,
    fixed: "left",
  },
  {
    title: "客户",
    dataIndex: "customer",
    width: 170,
  },
  {
    title: "城市",
    dataIndex: "city",
    width: 100,
  },
  {
    title: "金额",
    dataIndex: "amount",
    align: "right",
    width: 120,
  },
  {
    title: "状态",
    dataIndex: "status",
    width: 120,
  },
  {
    title: "负责人",
    dataIndex: "owner",
    width: 100,
  },
  {
    title: "创建时间",
    dataIndex: "createdAt",
    width: 120,
  },
  {
    title: "操作",
    dataIndex: "action",
    fixed: "right",
    width: 150,
  },
];

const statusConfig: Record<OrderStatus, { color: string; label: string }> = {
  pending: {
    color: "gold",
    label: "待确认",
  },
  processing: {
    color: "blue",
    label: "进行中",
  },
  done: {
    color: "green",
    label: "已完成",
  },
  blocked: {
    color: "red",
    label: "已阻塞",
  },
};

const amountFormatter = new Intl.NumberFormat("zh-CN", {
  style: "currency",
  currency: "CNY",
  maximumFractionDigits: 0,
});

const pagination = computed<TablePaginationConfig>(() => ({
  current: currentPage.value,
  pageSize: pageSize.value,
  total: tableData.value.length,
  showSizeChanger: true,
  showQuickJumper: true,
  pageSizeOptions: ["8", "12", "16"],
  showTotal: (total) => `共 ${total} 条`,
}));

const getStatusConfig = (status: unknown) =>
  statusConfig[status as OrderStatus] ?? statusConfig.pending;

const handleTableChange = (nextPagination: TablePaginationConfig) => {
  currentPage.value = nextPagination.current ?? 1;
  pageSize.value = nextPagination.pageSize ?? pageSize.value;
};

const handleDelete = (id: string, source: string) => {
  message.info(source + ": 点击的id: " + id);
};
</script>

<template>
  <main class="page-shell">
    <section class="table-panel">
      <div class="table-heading">
        <div>
          <h1>订单分页表格</h1>
          <p>本地 mock 数据，共 {{ tableData.length }} 条</p>
        </div>
      </div>

      <!-- 这里故意不加rowKey -->
      <a-table
        :columns="columns"
        :data-source="tableData"
        :pagination="pagination"
        :scroll="{ x: 970 }"
        bordered
        size="middle"
        @change="handleTableChange"
      >
        <template #bodyCell="{ column, text, record }">
          <template v-if="column.dataIndex === 'amount'">
            {{ amountFormatter.format(Number(text)) }}
          </template>

          <template v-else-if="column.dataIndex === 'status'">
            <a-tag :color="getStatusConfig(text).color">
              {{ getStatusConfig(text).label }}
            </a-tag>
          </template>

          <template v-else-if="column.dataIndex === 'action'">
            <a-popconfirm
              title="确认删除这条订单吗？"
              ok-text="删除"
              cancel-text="取消"
              :ok-button-props="{ danger: true }"
              @confirm="handleDelete(record.id, 'antdv-next')"
            >
              <a-button danger size="small" type="link"
                >antdv-next删除</a-button
              >
            </a-popconfirm>

            <AntdPropconfirm
              title="确认删除这条订单吗？"
              ok-text="删除"
              cancel-text="取消"
              :ok-button-props="{ danger: true }"
              :overlay-style="{ zIndex: 2000 }"
              @confirm="handleDelete(record.id, 'ant-design-vue')"
            >
              <a-button danger size="small" type="link"
                >ant-design-vue删除</a-button
              >
            </AntdPropconfirm>
          </template>
        </template>
      </a-table>
    </section>
  </main>
</template>

<style scoped>
.page-shell {
  min-height: 100vh;
  padding: 32px;
  background: #f4f7fb;
}

.table-panel {
  max-width: 1120px;
  margin: 0 auto;
  padding: 24px;
  background: #ffffff;
  border: 1px solid #e6ebf2;
  border-radius: 8px;
  box-shadow: 0 16px 42px rgba(31, 45, 61, 0.08);
}

.table-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  margin-bottom: 20px;
}

.table-heading h1 {
  margin: 0;
  color: #172033;
  font-size: 22px;
  font-weight: 650;
  line-height: 1.25;
}

.table-heading p {
  margin: 6px 0 0;
  color: #667085;
  font-size: 14px;
}

:deep(.ant-table-wrapper) {
  overflow: hidden;
}

:deep(.ant-table-thead > tr > th) {
  font-weight: 650;
}

@media (max-width: 640px) {
  .page-shell {
    padding: 16px;
  }

  .table-panel {
    padding: 16px;
  }

  .table-heading {
    align-items: flex-start;
    flex-direction: column;
  }
}
</style>
