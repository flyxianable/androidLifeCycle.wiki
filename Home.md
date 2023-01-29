Welcome to the androidLifeCycle wiki!

## 一、参考

https://developer.android.com/guide/components/activities/activity-lifecycle?hl=zh-cn

https://www.jianshu.com/p/fb44584daee3

## 二、流程图

![image](https://user-images.githubusercontent.com/2321886/206989861-c656e473-c5f7-4f44-ab5c-525ad531f2a6.png)

## 三、调用顺序 （亲测）

### 1、Activity启动的调用顺序

onCreate ——>  onStart （可见） ——>   onResume （可交互）

### 2、Activity切换到后台的调用顺序

onPause ——> onStop

### 3、Activity关闭的调用顺序

onPause ——> onStop ——>  onDestroy

### 4、Activity切换回前台的调用顺序

onRestart ——> onStart ——> onResume

### 5、A跳转B的调用顺序

A：onPause ——> B顺序1( B：onCreate ——> B：onStart ——> B：onResume ) ——> A：onStop

### 6、关闭B的调用顺序 （在B页面按返回键）

B：onPause ——> A顺序3（ A： onRestart ——> A： onStart ——> A： onResume ） ——> B： onStop  ——>  B： onDestroy


