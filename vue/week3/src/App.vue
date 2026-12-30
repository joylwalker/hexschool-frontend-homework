<script setup>
import { ref, onMounted } from "vue";
import axios from "axios";
import { Modal } from "bootstrap";

const baseUrl = "https://ec-course-api.hexschool.io/v2";
const apiPath = "joylwalker";

// 登入狀態
const isLoggedin = ref(false);

// 登入表單資料
const user = ref({
  username: "",
  password: "",
});

// 產品列表資料
const products = ref([]);

// 查看細節產品資料
const selectedProduct = ref(null);

// 新增或編輯的暫存產品資料
const tempProduct = ref({});

// 判斷是否為新增產品
const isNew = ref(true);

// 取得產品 Modal 的 Dom 元素
const productModal = ref(null);

// 是否正在儲存產品
const isSaving = ref(false);

// 串接登入 API
// async：非同步函式
const login = async function () {
  // 執行非同步登入功能
  try {
    // try：嘗試執行可能發生錯誤的程式碼
    // await：等這個 Promise 完成再往下進行
    const res = await axios.post(`${baseUrl}/admin/signin`, user.value);

    // 判斷登入是否成功
    if (res.data.success) {
      // 物件解構：取出 Token ＆ 到期時間
      const { token, expired } = res.data;

      // 將 Token 存入 Cookie，並設定到期時間與適用路徑
      document.cookie = `hexToken=${token}; expires=${new Date(expired).toUTCString()}; path=/;`;

      // 設定 Axios 預設 Header，後續透過此 axios 發送的請求都會自動攜帶 Token
      axios.defaults.headers.common["Authorization"] = token;
      console.log(res.data.message);

      // 更新登入狀態
      isLoggedin.value = true;

      // 取得產品列表
      await getProducts();
    } else {
      console.log(res.data.message);
    }
  } catch (err) {
    console.log(err.message);
  }
};

// 讀取 Cookie 中的登入憑證
const getSavedToken = () => {
  // 讀取 Cookie
  // document.cookie 型別是字串
  const tokenCookie = document.cookie
    .split("; ")
    .find((item) => item.startsWith("hexToken="));

  // 計算 "hexToken=" 後的字串長度
  return tokenCookie?.slice("hexToken=".length);
};

// 建立驗證登入函式
const checkLogin = async function () {
  // 取得已儲存的 Token
  const savedToken = getSavedToken();

  // 判斷是否有 Token
  if (!savedToken) {
    isLoggedin.value = false;
    return;
  }

  // 設定 Axios 預設 Header
  axios.defaults.headers.common["Authorization"] = savedToken;

  // 呼叫登入驗證 API
  try {
    const res = await axios.post(`${baseUrl}/api/user/check`);

    // 確認後端回傳結果
    console.log(res.data); // {success: true, uid: 'rAHC32PP7KUb0n1sReTKMcAlHVq2'}
    console.log(res.data.success); // true

    // 根據 API 回傳結果更新登入狀態
    isLoggedin.value = res.data.success;

    // 驗證成功後，回傳產品列表
    if (isLoggedin.value) {
      await getProducts();
    }
  } catch (err) {
    isLoggedin.value = false;
    console.log(err.message);
  }
};

// 取得後台產品資料
const getProducts = async function () {
  try {
    const res = await axios.get(`${baseUrl}/api/${apiPath}/admin/products/all`);
    console.log(res.data);
    console.table(res.data.products);

    // 將產品資料轉為陣列
    products.value = Object.values(res.data.products);
  } catch (err) {
    console.log(err.message);
  }
};

// 建立查看產品函式
function viewProduct(product) {
  selectedProduct.value = product;
}

// 建立開啟 Modal 函式
function openProductModal(mode, product) {
  // 判斷是否為新增產品模式
  if (mode === "new") {
    isNew.value = true;

    // 初始化空白產品資料
    tempProduct.value = {
      title: "",
      category: "",
      origin_price: 0,
      price: 0,
      unit: "",
      description: "",
      content: "",
      is_enabled: 0,
      imageUrl: "",
      imagesUrl: [],
    };
  } else {
    isNew.value = false;

    // 複製產品資料、排除空白附圖網址
    // filter() 本身就會回傳一個新的陣列，所以不需要再透過展開運算子複製一次。
    tempProduct.value = {
      // 淺拷貝整個產品物件
      ...product,

      // 附圖陣列：建立新陣列並篩選元素
      imagesUrl: (product.imagesUrl || []).filter((image) => {
        return image ? true : false;
      }),
    };
  }

  // 驗證暫存產品資料
  console.log(tempProduct.value);

  // 取得或建立 Bootstrap Modal 實例
  const modal = Modal.getOrCreateInstance(productModal.value);

  // 開啟 Modal
  modal.show();
}

// 新增附圖欄位
function addImage() {
  // 在暫存產品的附圖陣列末端新增一個空字串，並透過 v-for 自動渲染新的輸入框
  tempProduct.value.imagesUrl.push("");
}

// 刪除指定附圖
function removeImage(index) {
  // 依據索引值，移除附圖陣列中的指定元素
  tempProduct.value.imagesUrl.splice(index, 1);
}

// 串接刪除產品 API
const deleteProduct = async function (product) {
  // 確定是否刪除指定產品
  const confirmed = window.confirm(`確定要刪除「${product.title}」嗎？`);
  if (!confirmed) return;

  try {
    const res = await axios.delete(
      `${baseUrl}/api/${apiPath}/admin/product/${product.id}`,
    );
    console.log(res.data);

    // 判斷是否刪除成功
    if (res.data.success) {
      // 如果 selectedProduct.value 是 null 或 undefined，就會停止讀取並回傳 undefined，避免程式報錯。
      if (selectedProduct.value?.id === product.id) {
        selectedProduct.value = null;
      }
    }

    // 重新取得產品列表
    await getProducts();
  } catch (err) {
    console.log(err.message);
  }
};

// 串接新增產品 API
const createProduct = async function () {
  try {
    // axios.post(url, data, config);
    const res = await axios.post(`${baseUrl}/api/${apiPath}/admin/product`, {
      data: tempProduct.value,
    });
    console.log(res.data);

    // 判斷是否成功
    if (res.data.success) {
      // 取得 Modal 實例
      const modal = Modal.getOrCreateInstance(productModal.value);

      modal.hide();
      await getProducts();
    }
  } catch (err) {
    console.log(err.message);
  }
};

// 串接編輯產品 API
const updateProduct = async function () {
  try {
    const res = await axios.put(
      `${baseUrl}/api/${apiPath}/admin/product/${tempProduct.value.id}`,
      {
        data: tempProduct.value,
      },
    );
    console.log(res.data);

    // 判斷是否成功
    if (res.data.success) {
      // 取得 Modal 實例
      const modal = Modal.getOrCreateInstance(productModal.value);

      modal.hide();
      await getProducts();

      // 同步更新目前查看的產品細節
      if (selectedProduct.value?.id === tempProduct.value.id) {
        // 尋找更新後的產品資料
        const updatedProduct = products.value.find((product) => {
          return product.id === tempProduct.value.id;
        });
        // 更新查看細節產品資料
        selectedProduct.value = updatedProduct || null;
      }
    }
  } catch (err) {
    console.log(err.message);
  }
};

// 判斷執行新增或編輯產品功能
async function saveProduct() {
  if (isSaving.value) return;
  isSaving.value = true;

  try {
    if (isNew.value) {
      await createProduct();
    } else {
      await updateProduct();
    }
  } finally {
    isSaving.value = false;
  }
}

// 註冊元件掛載完成後要執行的函式(傳遞函式本身)
onMounted(checkLogin);
</script>

<template>
  <!-- 登入頁面 -->
  <div class="container" v-if="!isLoggedin">
    <div class="row justify-content-center">
      <h1 class="h3 mb-3 font-weight-normal">請先登入</h1>
      <div class="col-8">
        <form @submit.prevent="login" id="form" class="form-signin">
          <div class="form-floating mb-3">
            <input
              v-model="user.username"
              type="email"
              class="form-control"
              id="username"
              placeholder="name@example.com"
              required
              autofocus
            />
            <label for="username">Email address</label>
          </div>
          <div class="form-floating">
            <input
              v-model="user.password"
              type="password"
              class="form-control"
              id="password"
              placeholder="Password"
              required
            />
            <label for="password">Password</label>
          </div>
          <button class="btn btn-lg btn-primary w-100 mt-3" type="submit">
            登入
          </button>
        </form>
      </div>
    </div>
    <p class="mt-5 mb-3 text-muted">&copy; 2021~∞ - 六角學院</p>
  </div>

  <!-- 產品頁面 -->
  <div class="container" v-else>
    <div class="row py-3">
      <div class="col-md-6">
        <h2>產品列表</h2>
        <div class="text-end mt-4">
          <button
            @click="openProductModal('new')"
            type="button"
            class="btn btn-primary"
          >
            建立新產品
          </button>
        </div>
        <table class="table table-hover align-middle mt-4">
          <thead>
            <tr>
              <th width="150">產品名稱</th>
              <th width="120">原價</th>
              <th width="120">售價</th>
              <th width="150">是否啟用</th>
              <th width="120">查看細節</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="product in products" :key="product.id">
              <td width="150">{{ product.title }}</td>
              <td width="120">{{ product.origin_price }}</td>
              <td width="120">{{ product.price }}</td>
              <td width="150">
                <span v-if="product.is_enabled" class="text-success">啟用</span>
                <span v-else>未啟用</span>
              </td>
              <td width="120">
                <div class="d-flex flex-column align-items-center gap-1">
                  <button
                    @click="viewProduct(product)"
                    type="button"
                    class="btn btn-outline-primary btn-sm"
                  >
                    查看
                  </button>
                  <button
                    @click="openProductModal('edit', product)"
                    type="button"
                    class="btn btn-outline-warning btn-sm"
                  >
                    編輯
                  </button>
                  <button
                    @click="deleteProduct(product)"
                    type="button"
                    class="btn btn-outline-danger btn-sm"
                  >
                    刪除
                  </button>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
        <p>
          目前有 <span>{{ products.length }}</span> 項產品
        </p>
      </div>
      <div class="col-md-6">
        <h2>單一產品細節</h2>
        <template v-if="selectedProduct">
          <div class="card mb-3">
            <img
              :src="selectedProduct.imageUrl"
              class="card-img-top primary-image"
              alt="主圖"
            />
            <div class="card-body">
              <h5 class="card-title">
                {{ selectedProduct.title }}
                <span class="badge bg-primary ms-2">{{
                  selectedProduct.category
                }}</span>
              </h5>
              <p class="card-text">
                商品描述：{{ selectedProduct.description }}
              </p>
              <p class="card-text">商品內容：{{ selectedProduct.content }}</p>
              <div class="d-flex">
                <p class="card-text me-2">{{ selectedProduct.price }}</p>
                <p class="card-text text-secondary">
                  <del>{{ selectedProduct.origin_price }}</del>
                </p>
                元 / {{ selectedProduct.unit }}
              </div>
            </div>
          </div>
          <template
            v-for="(image, index) in selectedProduct.imagesUrl"
            :key="index"
          >
            <img v-if="image" :src="image" alt="" class="images m-2" />
          </template>
        </template>
        <p v-else class="text-secondary">請選擇一個商品查看</p>
      </div>
    </div>
  </div>

  <!-- 產品 Modal -->
  <div
    ref="productModal"
    class="modal fade"
    tabindex="-1"
    aria-labelledby="productModalLabel"
    aria-hidden="true"
  >
    <div class="modal-dialog modal-lg">
      <div class="modal-content">
        <!-- 標題 -->
        <div class="modal-header">
          <h1 class="modal-title fs-5" id="productModalLabel">
            {{ isNew ? "新增產品" : "編輯產品" }}
          </h1>
          <button
            type="button"
            class="btn-close"
            data-bs-dismiss="modal"
            aria-label="Close"
          ></button>
        </div>

        <!-- 內容 -->
        <div class="modal-body text-start">
          <div class="row g-3">
            <!-- 左側：圖片管理 -->
            <div class="col-md-4">
              <!-- 產品主圖 -->
              <div class="mb-3">
                <label for="imageUrl" class="form-label">主圖網址</label>
                <input
                  v-model="tempProduct.imageUrl"
                  type="url"
                  id="imageUrl"
                  class="form-control"
                  placeholder="請輸入圖片網址"
                />
                <img
                  v-if="tempProduct.imageUrl"
                  class="img-fluid rounded mt-3"
                  :src="tempProduct.imageUrl"
                  alt="產品主圖"
                />
              </div>
              <!-- 產品附圖 -->
              <h6>產品附圖</h6>
              <!-- 新增圖片按鈕 -->
              <button
                @click="addImage"
                type="button"
                class="btn btn-outline-primary btn-sm w-100 mb-3"
              >
                新增圖片
              </button>
              <!-- 附圖列表 -->
              <div
                v-for="(image, index) in tempProduct.imagesUrl"
                :key="index"
                class="mb-3"
              >
                <label :for="'imagesUrl-' + index" class="form-label"
                  >附圖網址{{ index + 1 }}</label
                >
                <input
                  v-model="tempProduct.imagesUrl[index]"
                  type="url"
                  :id="'imagesUrl-' + index"
                  class="form-control"
                  placeholder="請輸入圖片網址"
                />
                <img
                  v-if="image"
                  class="img-fluid rounded mt-3"
                  :src="image"
                  alt="產品附圖"
                />

                <!-- 刪除圖片按鈕 -->
                <button
                  @click="removeImage(index)"
                  type="button"
                  class="btn btn-outline-danger btn-sm w-100 mt-2"
                >
                  刪除圖片
                </button>
              </div>
            </div>
            <!-- 右側：產品資料 -->
            <div class="col-md-8">
              <div class="row g-3">
                <!-- 產品名稱 -->
                <div class="col-12">
                  <div>
                    <label for="title" class="form-label">產品名稱</label>
                    <input
                      v-model="tempProduct.title"
                      type="text"
                      id="title"
                      class="form-control"
                      placeholder="請填寫產品名稱"
                    />
                  </div>
                </div>
                <!-- 產品描述 -->
                <div class="col-12">
                  <div>
                    <label for="description" class="form-label">產品描述</label>
                    <input
                      v-model="tempProduct.description"
                      type="text"
                      id="description"
                      class="form-control"
                      placeholder="請填寫產品描述"
                    />
                  </div>
                </div>
                <!-- 產品內容 -->
                <div class="col-12">
                  <div>
                    <label for="content" class="form-label">產品內容</label>
                    <input
                      v-model="tempProduct.content"
                      type="text"
                      id="content"
                      class="form-control"
                      placeholder="請填寫產品內容"
                    />
                  </div>
                </div>
                <!-- 分類 -->
                <div class="col-6">
                  <div>
                    <label for="category" class="form-label">分類</label>
                    <input
                      v-model="tempProduct.category"
                      type="text"
                      id="category"
                      class="form-control"
                      placeholder="請輸入產品分類"
                    />
                  </div>
                </div>
                <!-- 單位 -->
                <div class="col-6">
                  <div>
                    <label for="unit" class="form-label">單位</label>
                    <input
                      v-model="tempProduct.unit"
                      type="text"
                      id="unit"
                      class="form-control"
                      placeholder="請輸入產品單位"
                    />
                  </div>
                </div>
                <!-- 原價 -->
                <div class="col-6">
                  <div>
                    <label for="origin_price" class="form-label">原價</label>
                    <input
                      v-model="tempProduct.origin_price"
                      type="number"
                      id="origin_price"
                      class="form-control"
                      placeholder="請輸入產品原價"
                    />
                  </div>
                </div>
                <!-- 售價 -->
                <div class="col-6">
                  <div>
                    <label for="price" class="form-label">售價</label>
                    <input
                      v-model="tempProduct.price"
                      type="number"
                      id="price"
                      class="form-control"
                      placeholder="請輸入產品售價"
                    />
                  </div>
                </div>
                <!-- 是否啟用 -->
                <div class="col-12">
                  <div class="form-check">
                    <input
                      v-model="tempProduct.is_enabled"
                      :true-value="1"
                      :false-value="0"
                      type="checkbox"
                      id="is_enabled"
                      class="form-check-input"
                    />
                    <label class="form-check-label" for="is_enabled">
                      是否啟用
                    </label>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- 底部按鈕 -->
        <div class="modal-footer">
          <button
            type="button"
            class="btn btn-secondary"
            data-bs-dismiss="modal"
          >
            關閉
          </button>
          <button @click="saveProduct" type="button" class="btn btn-primary">
            {{ isNew ? "確認新增" : "確認編輯" }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped></style>
