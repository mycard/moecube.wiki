从mycard 0.9.8版本开始，支持linux平台
> 如果您正在使用linux并且喜欢mycard，请帮助我们维护mycard for linux，否则可能由于缺少维护而在某版本更新后不可用  
> 目前我们只提供了64位版本，如果您在使用32位版本请帮助我们编译  
> 联系方式: zh99998@gmail.com  

下载:
[https://my-card.in](https://my-card.in)

依赖:
* [Ruby (1.9.3)](http://www.ruby-lang.org/)
* [Ruby/SDL](http://www.kmc.gr.jp/~ohai/rubysdl.en.html)
* [文泉驿微米黑](http://wenq.org/wqy2/index.cgi?MicroHei)

在大多数发行版中，系统源里都提供了这些组件

以下以fedora为例，如果您在使用其他发行版，请帮助我们完善这一页面
## fedora 18 x86-64
```bash
$ [sudo] yum install gcc make ruby-devel rubygem-bundler SDL-devel SDL_mixer-devel SDL_ttf-devel SDL_image-devel wqy-microhei-fonts
$ cd </path/to/mycard>
$ bundle install
$ ./mycard.sh
```