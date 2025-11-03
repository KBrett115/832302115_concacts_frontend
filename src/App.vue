<script setup>
import { ref } from 'vue'
import axios from 'axios'

get_list()

const value = ref('')
const list = ref([])
async function get_list(){
  const res = await axios({
    url:"https://sfuogmcciewn.sealosbja.site/api/get_list",
    method:"GET"
  })
  console.log(res)  
  list.value = res.data.data
}

async function add() {
  await axios({
    url:"https://sfuogmcciewn.sealosbja.site/api/add",
    method:"POST",
    data:{
      value: value.value
    }
  })
  get_list()
  value.value = ''
}

async function del(id) {
  await axios({
    url:"https://sfuogmcciewn.sealosbja.site/api/del/"+id,
    method:"POST",
    data:{
      id: id
    }
  })
  get_list()
}
</script>
<template>
  <div class="app">
    <div class="title">Contact List</div>

    <div class="form">
      <input
        v-model="value"
        type="text"
        class="input"
        placeholder="Add a contact"
      />
      <div @click="add" class="button">Add Contact</div>
    </div>

    <div
      v-for="(item,_id) in list"
      class="item"
    >
      <div>
        <span class="name">{{ item.value }}</span>
      </div>

      <div @click="del(item._id)" class="del">del</div>
    </div>
  </div>
</template>

<style scoped>
.app {
  box-sizing: border-box;
  margin-top: 40px;
  margin-left: 1%;
  padding-top: 30px;
  width: 98%;
  height: 500px;
  background: #ffffff;
  border-radius: 5px;
}

.title {
  text-align: center;
  font-size: 30px;
  font-weight: 700;
}

.form {
  padding-left: 50px;
  padding-right: 50px;
  padding-top: 20px;
  display: flex;
  margin: 20px 0 30px 20px;
}

.button {
  width: 20%;
  height: 52px;
  border-radius: 0 20px 20px 0;

  text-align: center;
  background: linear-gradient(
    to right,
    rgb(203, 119, 203),
    rgb(101, 101, 231)
  );
  color: #fff;
  line-height: 52px;
  cursor: pointer;
  font-size: 14px;
  user-select: none;
}

.input {
  padding-left: 50px;
  border-radius: 20px 0 0 20px;
  border: 1px solid #dfe1e5;
  outline: none;
  width: 80%;
  height: 50px;
}

.item {
  box-sizing: border-box;
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 80%;
  height: 50px;
  margin: 8px auto;
  padding: 16px;
  border-radius: 20px;
  box-shadow: rgba(149, 157, 165, 0.2) 0px 8px 20px;
}

.del {
  color: red;
}


</style>