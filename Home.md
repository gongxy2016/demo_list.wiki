tip:
通过AndroidManifest.xml来更改进入对应的demo界面，如下代码放在哪个activity标签下，就是启动对应的activity
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>

### DemoCamera  
调用系统相机
### DemoNetActivity 
使用okhttp请求网络；使用webvie#w加载url
### DemoSqliteDatabase 
sqlite数据库案例，调用了基本的增删改查
### DemoMyWidget
自定义控件demo