```vue
<v-tab-transition :hide-on-leave="true">
 <v-tabs-item v-model="mainTab" :tourchless="true">
   <v-tab-item v-for="(item, index) in tabItems">
      <component is="item.component" v-bind="item.props" :routeQuery="routeQuery" />
   </v-tab-item>
 </v-tabs-item>
</v-tab-transition>
```
```vue
computed:{
  routeQuery(){
     return{
        hospitalId: this.$route.query.hospitalId,
        hospitalName: this.$route.query.hospitalName,
        equipmentId: this.$route.query.equipmentId
     }
  }
}
```
- child
```vue
props: {
  routeQuery: {
    type: Object,
    require: true,
    default: () => {}
  }
}

fetchEquipmentDataFile(){
   alert(this.routeQuery.equipmentId);
} 
```


