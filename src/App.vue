<script setup>
import {ref, onMounted} from 'vue';
import axios from "axios";

const API_BASE = import.meta.env.VITE_API_BASE;
const API_PATH = import.meta.env.VITE_API_PATH;

const isAuth = ref(false);
const formData = ref({
  username: "",
  password: ""
});
const products = ref([]);
const temProducts = ref(null);

const handleSubmit = async () =>{
  try{
    const response = await axios.post(`${API_BASE}/admin/signin`,formData.value);
    const {token,expired} = response.data;

    //設定Cookie
    document.cookie =`hexToken=${token}; path=/; expires=${new Date(expired).toUTCString()}`;
    axios.defaults.headers.common.Authorization = token;
    await getProducts();
    isAuth.value = true;

  }catch(error){
    console.log(error.response?.data?.message || error.message);
  }
};

const getProducts = async () =>{
  try{
    const response = await axios.get(`${API_BASE}/api/${API_PATH}/admin/products`);
    products.value = response.data.products;
  }catch(error){
    console.log(error.response?.data?.message || error.message);
  }
}

const checkLogin = async () =>{
  try{
    //從cookie中取得token
     const token = document.cookie
    .split("; ")
    .find((row) => row.startsWith("hexToken="))
    ?.split("=")[1];

    if(!token) return;
    // console.log(token);
    axios.defaults.headers.common.Authorization = token;

    await axios.post(`${API_BASE}/api/user/check`);
    await getProducts();
    isAuth.value = true;

  }catch(error){
    console.log(error.response?.data?.message || error.message);
  }
}

onMounted(() => checkLogin());

</script>

<template>
 <div v-if="!isAuth" class="container login">
        <div class="row justify-content-center">
          <h1 class="h3 mb-3 font-weight-normal">
            請先登入
          </h1>
          <div class="col-8">
            <form id="form" class="form-signin" @submit.prevent="handleSubmit">
              <div class="form-floating mb-3">
                <input type="email" v-model="formData.username" class="form-control" id="username"
                  placeholder="name@example.com" required autofocus>
                <label for="username">Email address</label>
              </div>
              <div class="form-floating">
                <input type="password" v-model="formData.password" class="form-control" id="password"
                  placeholder="Password" required>
                <label for="password">Password</label>
              </div>
              <button class="btn btn-lg btn-primary w-100 mt-3" type="submit">
                登入
              </button>
            </form>
          </div>
        </div>
        <p class="mt-5 mb-3 text-muted">
          &copy; 2026 ~∞ - 六角學院
        </p>
      </div>
  <template v-else>
    <div class="container">
          <div class="row py-3 g-3">
              <div class="col-md-6">
              <h2>產品列表</h2>
              <table class="table table-hover mt-4">
                  <thead>
                  <tr>
                      <th width="150">產品名稱</th>
                      <th width="120">
                      原價
                      </th>
                      <th width="120">
                      售價
                      </th>
                      <th width="150">
                      是否啟用
                      </th>
                      <th width="120">
                      查看細節
                      </th>
                  </tr>
                  </thead>
                  <tbody>
                  <tr v-for="product in products" :key="product.id">
                      <td width="150">{{product.title}}</td>
                      <td width="120">
                      {{product.origin_price}}
                      </td>
                      <td width="120">
                      {{product.price}}
                      </td>
                      <td width="150">
                      <span class="text-success" v-if="product.is_enabled">啟用</span>
                      <span v-else>未啟用</span>
                      </td>
                      <td width="120">
                      <button type="button" class="btn btn-primary" @click = "temProducts = product">查看細節</button>
                      </td>
                  </tr>
                  </tbody>
              </table>
              <p>目前有 <span>{{products.length}}</span> 項產品</p>
              </div>
              <div class="col-md-6">
              <h2>單一產品細節</h2>
              <template v-if="temProducts">
                  <div class="card mb-3">
                  <img :src="temProducts.imageUrl" class="card-img-top primary-image" alt="主圖">
                  <div class="card-body">
                      <h5 class="card-title">
                      {{temProducts.title}}
                      <span class="badge bg-primary ms-2">{{temProducts.category}}</span>
                      </h5>
                      <p class="card-text">商品描述：{{temProducts.description}}</p>
                      <p class="card-text">商品內容：{{temProducts.content}}</p>
                      <div class="d-flex">
                      <p class="card-text me-2">{{temProducts.unit}}</p>
                      <p class="card-text text-secondary"><del>{{temProducts.origin_price}}</del></p>
                      元 / {{temProducts.price}}
                      </div>
                  </div>
                  </div>
                  <template v-for = "url in temProducts.imagesUrl" :key="url" >
                  <img :src="url" alt="附圖" class="images m-2">
                  </template>
              </template>
              <p v-else class="text-secondary">請選擇一個商品查看</p>
              
              </div>
          </div>
          </div>
  </template>

</template>
