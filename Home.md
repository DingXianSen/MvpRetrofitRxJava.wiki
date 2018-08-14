* 
***
丁先森 博客园
Android项目基础搭建Mvp+RxJava+Retrofit
项目包含屏幕适配类库，可以直接引入使用
### 适配效果



app引入类库然后在项目AndroidManifest.xml中application标签下添加对应的配置即可
` <!--自定义适配方法尺寸信息,注意标签-->
        <!--注意这里要记得设置，否则会在util中报空指针错误-->
        <!--屏幕宽度-->
        <meta-data/n
            android:name="designwidth"
            android:value="1080" />
        <meta-data
            android:name="designdpi"
            android:value="480" />
        <meta-data
            android:name="fontsize"
            android:value="1.0" />
        <meta-data
            android:name="unit"
            android:value="px" />`