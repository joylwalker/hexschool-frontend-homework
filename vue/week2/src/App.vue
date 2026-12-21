<script setup>
import { ref, onMounted } from "vue";
import axios from "axios";

const baseUrl = "https://ec-course-api.hexschool.io/v2";
const apiPath = "joylwalker";

// 登入表單資料
const isLoggedin = ref(false);

// 產品資料
const products = ref([]);

// 單一產品資料
const selectedProduct = ref(null);

const user = ref({
  username: "",
  password: "",
});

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

      // 驗證登入狀態
      await checkLogin();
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
    const res = await axios.get(`${baseUrl}/api/${apiPath}/admin/products`);
    console.log(res.data);

    // 將 API 回傳的產品存入響應式陣列
    products.value = res.data.products;
  } catch (err) {
    console.log(err.message);
  }
};

// 建立查看產品函式
function viewProduct(product) {
  selectedProduct.value = product;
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
        <table class="table table-hover mt-4">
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
                <button
                  @click="viewProduct(product)"
                  type="button"
                  class="btn btn-primary"
                >
                  查看細節
                </button>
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
</template>

<style scoped></style>
