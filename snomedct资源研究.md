## 背景
pharmgkb资源整理时发现 phenotype有关联的snomedct id（uk版本），于是想借助 sct -> icd10映射对这些phenotype进行汉化；以UK版为例阐述

## 浏览
1. 一个简洁版的sct搜索浏览器
https://snomedbrowser.com/

2. 层级搜索
https://termbrowser.nhs.uk/?perspective=full&conceptId1=62251004&edition=uk-edition&release=v20220511&server=https://termbrowser.nhs.uk/sct-browser-api/snomed&langRefset=999001261000000100,999000691000001104

## 下载
1. 创建账户
https://isd.digital.nhs.uk/trud/user/guest/filters/0/account/form
2. 登录
https://isd.digital.nhs.uk/trud/users/guest/filters/0/login/form
3. 订阅
https://isd.digital.nhs.uk/trud/users/authenticated/filters/0/categories/26/items/439/unsubscribe/confirm

需先订阅才可下载

4. 下载
页面跳转后，点击相应文件即可下载
或者参考使用API方式下载：https://isd.digital.nhs.uk/trud/users/authenticated/filters/2/api