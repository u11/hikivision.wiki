摄像头硬件:海康网络摄像头DS-2CD3T45-I5

参看了资料:> http://www.jianshu.com/p/75aac9258637

rtsp://[username]:[passwd]@[ip]:[port]/[codec]/[channel]/[subtype]/av_stream

说明：
username：用户名，例如admin
passwd：密码，例如12345
ip：设备的ip地址，例如192.0.0.64
port：端口号默认554，若为默认可以不写
codec：有h264、MPEG-4、mpeg4这几种
channel：通道号，起始为1
subtype：码流类型，主码流为main,子码流为sub

作者：GeekMonKey
链接：http://www.jianshu.com/p/75aac9258637
來源：简书
著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。

我最终的访问方式是这样的 
rtsp://admin:admin001@192.168.1.64:554/h264/ch1/main/av_stream

VLC是在VLC官方下载的
结果就可以访问了

http://www.videolan.org/vlc/download-ubuntu.html

无论是linux还是windows都已经亲测 可以播放了 下来就是加油加油加油 