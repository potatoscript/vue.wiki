```vue.js
this.$axios
    .get(process.env.API.EQUIPMENT_OTHER_DATA, config)
    .then((response)=> {
       if(response.data != null){
          for(const [key, value] of Object.entries(response.data)){
             const keyItem = String(key).split('/')
             if(keyItem[0] === 'equipment') {
                value.csvPathName = value.equipementDataOccurrenceData
                self.settingItemDataList.push(value)
             }
          }
       }
    })
```