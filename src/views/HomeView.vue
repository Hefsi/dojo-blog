<template>
  <div class="home">
   home
   <p ref="p"> My name is {{ name }} and My age is  {{ age }}</p>
   <button @click="handleClick">click me</button>
   <input type="text" v-model="name">
   <button @click="age++">Increase age</button>
   <button @click="age--">Decrease age</button>
   <h2>Refs</h2>
   <p>{{ ninjaone.name }} - {{ ninjaone.age }}  </p>
   <button @click="updateninjaone">update ninjaone</button>

   <h2>Reactive</h2>
   <p>{{ ninjatwo.name }} - {{ ninjatwo.age }} </p>
   <button @click="updateninjatwo">update ninjatwo</button>
  </div>
  <h3>names</h3>
  <input type="text" v-model="searchname">
  <p>search term:  {{ searchname }}</p>
  <button @click="handleclick">stop watching</button>
  <div v-for="name in matchingnames" :key="name">
   <p>{{ name }}</p>
  </div>
</template>

<script>
import { ref, reactive, computed, watch, watchEffect } from 'vue'


export default {
  name: 'HomeView',
  // setup() runs before any life cycle hook

  //  mounted(){
  //   console.log('mounted')
  // },
  //   created(){
  //   console.log('created')
  // },
  // setup(){
  //   console.log("setup function run")
  // }

   // this is composition api which help to

  //  to group logic together in setup()
  //  easily create reusable logic (functions)

  setup(){
    // local variables 
    // are not reactive values

    // grab element in template using ref
    // for manipulation dom element
    // before manipulation
    //  return values for association
    const p = ref(null)
   
   // make local variables 
   // reactive with ref
   // before use of ref 
   // make sure you have imported
    const  name = ref('mario')
    const  age = ref(30)


    // another way of create reactive values
    //  use reactive first from vue then use 

    const ninjaone = ref({name: 'mario', age: 30})

    const ninjatwo = reactive({name: 'luigi', age: 35})

    const nameone = ref('mario')

    // primitive values do not work with reactive
    // const nametwo = reactive('luigi')

    const updateninjaone = () => {
      ninjaone.value.name = 'luigi'
      ninjaone.value.age = 40
    }


    const updateninjatwo = () => {
      // here is a major difference with ref
      // where by ref uses ninjaone.value.name = ''
      // while reactive uses ninjatwo.name = ''

      ninjatwo.name = 'shaun'
      ninjatwo.age = 45
    }

    // so to use variables, functions 
    // in template we have to return so as to be as global variables, functions

    // return {name:name,age:age} return key, value pair and you can shorten as
    const handleClick = () => {
      console.log(p, p.value)
      // do not update in template
      // name = 'luigi'

      // this update in template by use of ref
      name.value = 'luigi'
      age .value = 35
      p.value.classList.add('test')

      // p.value.textContent = 'hello, ninjas!'
    }


   // computed property

  //  const jina = computed(() => {
  //   return 'shaun'
  //  })

  const names = ref(['mario','yoshi','luigi','toad',  'bowser', 'koopa','peach'])
  const searchname = ref(null)

  const stopwatch = watch(searchname, () => {
    console.log('watch function ran')
  })

// i think this is best function to run for watching
 const stopeffect = watchEffect(() => {
    console.log('watchEffect function ran', searchname.value)
  })

  const handleclick = () => {
    stopwatch()
    stopeffect()
  }

  const matchingnames = computed(() => {
    return names.value.filter( name => name.includes(searchname.value))
  })

    return { name, age, handleClick, p, 
    ninjaone, updateninjaone,
     ninjatwo,updateninjatwo,
     nameone,names, searchname,matchingnames,handleclick}

    // values in data() are reactive
    // data(){
    //   return {
    //     name: ''
    //   }
    // }
  }

}
</script>
