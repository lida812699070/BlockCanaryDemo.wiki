app目录下build.gradle </br>
dependencies {</br>
   implementation project(path: ':mybolckcanary')</br>
}</br>
</br>
日志文件将在data/data/#{包名}/cache/blockCanary  目录下</br>
<p>
<img width="385" alt="image" src="https://user-images.githubusercontent.com/16331954/197131854-04781888-d18d-4d70-b6b9-f381898d24a3.png">
</p>
</br>
卡顿检测参数配置在BlockCanaryConfig.Builder中  参考注释</br>
其中blockThresholdTime表示卡顿检测的时间

