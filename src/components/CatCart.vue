<script setup>
// ref 包起來的變數，是被vue監聽的，為了可以響應式
// 當這個變數有改變時，他會自動去通知有用到這個變數的地方
// watch 可以監聽所有ref狀態什麼時候被更動
import { ref, watch } from 'vue'

// ref實際上是物件，當我要修改裡面的值，要用.value
const cats = ref([])
// 如果拿得到前面的就會拿前面的，如果拿不到就拿後面的
const cart = ref(JSON.parse(window.localStorage.getItem('shopping-cat')) || [])
const isOnlyShowAvailable = ref(false)
// 把cats改成async await，不然cats.value裡面還沒有東西
// 要把它變成子元件，再用suspense標籤包起來才有辦法使用
const res = await fetch('/data.json')
const data = await res.json()
cats.value = data.cats
cats.value.forEach((d) => (d.originalAmount = d.amount))

// fetch('/data.json')
//   .then((resp) => resp.json())
//   .then((data) => {
//     // 如果用let忘記寫value，就不會出現錯誤，但用const沒寫value就會出現錯誤
//     // 所以還是習慣性用const，才可以抓到錯誤
//     cats.value = data.cats
//   })

const addToCart = function (cat) {
  const c = cart.value.find((c) => c.id == cat.id)
  if (c) {
    c.qty++
  } else {
    cart.value.push({
      qty: 1,
      ...cat,
    })
  }
}

const removeFromCart = (catIdx) => {
  cart.value.splice(catIdx, 1)
}

const calSum = function () {
  //可以直接reduce那整組object本身，不用再把pricec或qty拿出來
  return cart.value.reduce((acc, cur) => acc + cur.price * cur.qty, 0)
}

const clearCart = function () {
  cart.value = []
}

const saveCart = function () {
  const cartStr = JSON.stringify(cart.value)
  window.localStorage.setItem('shopping-cat', cartStr)
}

// const updateAmount = function () {
//   cart.value.forEach((cat) => {
//     const target = cats.find((d) => cat.id === d.id)
//     // 要把原本的存起來，扣原本的amount
//     if (target) {
//       cat.amount = cat.originalAmount - target.qty
//     } else {
//       cat.amount = cat.originalAmount
//     }
//   })
// }

// immediate true 時，一進頁面watch就會執行一次
watch(
  cart,
  () => {
    saveCart()
    cats.value.forEach((cat) => {
      const target = cart.value.find((d) => cat.id === d.id)
      // element是產品列表的cats
      // target是購物車裡的cats
      if (target) {
        cat.amount = cat.originalAmount - target.qty
      } else {
        cat.amount = cat.originalAmount
      }
    })
    // cart.value.forEach((cat) => {
    //   const target = cats.find((d) => cat.id === d.id)
    //   // 要把原本的存起來，扣原本的amount
    //   target.amount = target.originalAmount - cat.qty
    // })
  },
  { deep: true, immediate: true },
)
</script>

<template>
  <main>
    <header>
      <nav class="shadow navbar bg-base-100">
        <div class="flex-1">
          <a class="text-xl btn btn-ghost"><i class="fas fa-gem"></i> 賺很大商店</a>
        </div>
        <div class="flex-none">
          <ul class="px-1 menu menu-horizontal">
            <li>
              <a href="https://github.com/5xTraining/shopping-cat-v3" target="_blank"
                ><i class="fa-brands fa-github"></i> GitHub</a
              >
            </li>
          </ul>
        </div>
      </nav>
    </header>

    <section class="container px-6 py-3 mx-auto">
      <p class="px-6 py-2 bg-yellow-400 rounded-full">請以認養取代購買！</p>

      <!-- v-model直接跟checkbox的true false綁定 -->
      <label><input v-model="isOnlyShowAvailable" type="checkbox" />僅顯示有庫存者</label>

      <div class="grid grid-cols-1 gap-3 my-2 lg:grid-cols-6 sm:grid-cols-3">
        <!-- cat start -->
        <!-- v-if不能在v-for裡面用 -->
        <div
          v-for="(cat, idx) in cats"
          :key="cat"
          class="shadow card bg-base-100"
          :class="{ 'opacity-30': cat.amount == 0 }"
          v-show="!(isOnlyShowAvailable && cat.amount == 0)"
        >
          <figure>
            <!-- 要操作的是屬性attributes而不是文字，所以不能直接用兩個大括號 -->
            <!-- 這裡要用另一個指令叫做v-bind -->
            <img :src="`/images/${cat.picture}`" :alt="cat.name" class="select-none" />
          </figure>
          <div class="card-body">
            <h5 class="card-title">{{ cat.name }}</h5>
            <p>${{ cat.price }}</p>
            <p>數量：{{ cat.amount }}</p>
            <div class="justify-end card-actions">
              <!-- v-on:click 可以寫成@click -->
              <!-- if amount >0 按鈕才會出現，而且整個tag會消失 -->
              <!-- 如果用v-show或是改class成hidden，只是用display:none的方式藏起來 -->
              <button v-if="cat.amount > 0" class="btn btn-primary" @click="addToCart(cat)">
                <i class="fas fa-cat"></i> 認養
              </button>
            </div>
          </div>
        </div>
        <!-- cat end -->
      </div>

      <section class="px-8 mt-12">
        <h2 class="text-3xl font-bold">認養清單</h2>
        <table class="table my-2">
          <thead>
            <tr class="text-lg">
              <th>名字</th>
              <th>數量</th>
              <th>手續費</th>
              <th>小計</th>
              <th></th>
            </tr>
          </thead>
          <tbody>
            <!-- item start -->
            <tr
              class="text-lg"
              :class="{ 'text-red-500': cat.qty > cat.originalAmount }"
              v-for="(cat, idx) in cart"
              :key="cat"
            >
              <td>{{ cat.name }}</td>
              <td>
                <!-- blur是when you unfocus from the input時 -->
                <input
                  type="number"
                  v-model="cat.qty"
                  min="1"
                  :max="cat.originalAmount"
                  class="input input-bordered"
                  @blur="
                    function () {
                      cat.qty = cat.qty > cat.originalAmount ? cat.originalAmount : cat.qty
                    }
                  "
                />
              </td>
              <td>${{ cat.price }}</td>
              <td>${{ cat.price * cat.qty }}</td>
              <td>
                <button @click="removeFromCart(idx)" class="btn btn-xs btn-primary">
                  <i class="fas fa-trash-alt"></i>
                </button>
              </td>
            </tr>
            <!-- item end -->
          </tbody>
          <tfoot class="text-lg bg-slate-100">
            <tr>
              <td colspan="2"></td>
              <td>總價</td>
              <td class="font-bold">${{ calSum() }}</td>
              <td></td>
            </tr>
          </tfoot>
        </table>
        <button class="btn btn-primary" @click="clearCart()">
          <i class="fas fa-baby-carriage"></i> 清空認養清單
        </button>
        <button class="btn btn-primary mx-4" @click="saveCart()">
          <i class="fa-solid fa-floppy-disk"></i> 暫存
        </button>
      </section>
    </section>
  </main>
</template>
