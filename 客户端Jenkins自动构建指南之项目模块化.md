关于组件或者说模块化开发模式的利弊，之前在有过挺多争论与探讨，比如说bang哥的这篇[iOS 组件化方案探索](http://blog.cnbang.net/tech/3080/)就比较中肯。但是大多数开发者对这种开发模式的探讨主要集中在模块间如何解耦，如何相互调用来提高开发/测试/扩展效率，当然也有一些理解不够的开发者纠结于组件间跳转使用URL(其实如bang所说，URL和模块化没有任何关系，URL在当中只是起到了一个key的作用)。关于此部分，虽然笔者所负责的项目也使用了模块化的开发协作方式，但是并不是今天的重点所以不再做过多赘述，这里主要简述一下模块化开发方式在项目管理和版本控制方面的意义。

#### 项目管理和版本控制
随着业务的不断发展，当一个项目的代码和开发人员不断增加，所有代码都放在一个工程中进行开发，特别是多个部门的开发共同协作的时候就会出现协作上的很多问题，比如说相互之间改代码所造成的代码冲突问题，不同部门团队之间开发进度不一致问题。解决这些问题的对策就是模块化开发，将项目根据业务拆分成多个项目，通过项目管理工具 Maven/CocoaPods 进行集成和版本管理。

#### Maven & Cocoapods
Maven是一个采用纯Java(Andorod)编写的开源项目管理工具，CocoaPods和Maven类似，只不过CocoaPods主要应用于iOS/MacOS项目，所以这里以CocoaPods为例。

前文[客户端Jenkins自动构建指南](https://github.com/whihail/AutoArchive/blob/master/README.md)中有讲过在项目构建之前通过 CocoaPods Update 下载依赖项目的最新代码进行集成。却没有详细说明如何实现，掌握的关键其实是[podspec文件](https://guides.cocoapods.org/syntax/podspec.html)，CocoaPods官网有较为详细的描述。

创建子项目对应的podspec文件，打开终端，进入子项目根目录，输入以下命令，回车
```
pod spec create demo
```

打开上一步创建好的podspec文件，其中没有注释的为必须配置项。
```
#
#  Be sure to run `pod spec lint demo.podspec' to ensure this is a
#  valid spec and to remove all comments including this before submitting the spec.
#
#  To learn more about Podspec attributes see http://docs.cocoapods.org/specification.html
#  To see working Podspecs in the CocoaPods repo see https://github.com/CocoaPods/Specs/
#

Pod::Spec.new do |s|

  # ―――  Spec Metadata  ―――――――――――――――――――――――――――――――――――――――――――――――――――――――――― #
  #
  #  These will help people to find your library, and whilst it
  #  can feel like a chore to fill in it's definitely to your advantage. The
  #  summary should be tweet-length, and the description more in depth.
  #

  s.name         = "demo"
  s.version      = "0.0.1"
  s.summary      = "A short description of demo."

  # This description is used to generate tags and improve search results.
  #   * Think: What does it do? Why did you write it? What is the focus?
  #   * Try to keep it short, snappy and to the point.
  #   * Write the description between the DESC delimiters below.
  #   * Finally, don't worry about the indent, CocoaPods strips it!
  s.description  = <<-DESC
                   DESC

  s.homepage     = "http://EXAMPLE/demo"
  # s.screenshots  = "www.example.com/screenshots_1.gif", "www.example.com/screenshots_2.gif"


  # ―――  Spec License  ――――――――――――――――――――――――――――――――――――――――――――――――――――――――――― #
  #
  #  Licensing your code is important. See http://choosealicense.com for more info.
  #  CocoaPods will detect a license file if there is a named LICENSE*
  #  Popular ones are 'MIT', 'BSD' and 'Apache License, Version 2.0'.
  #

  s.license      = "MIT (example)"
  # s.license      = { :type => "MIT", :file => "FILE_LICENSE" }


  # ――― Author Metadata  ――――――――――――――――――――――――――――――――――――――――――――――――――――――――― #
  #
  #  Specify the authors of the library, with email addresses. Email addresses
  #  of the authors are extracted from the SCM log. E.g. $ git log. CocoaPods also
  #  accepts just a name if you'd rather not provide an email address.
  #
  #  Specify a social_media_url where others can refer to, for example a twitter
  #  profile URL.
  #

  s.author             = { "chengjiaming" => "chengjiaming@live.com" }
  # Or just: s.author    = "chengjiaming"
  # s.authors            = { "chengjiaming" => "chengjiaming@live.com" }
  # s.social_media_url   = "http://twitter.com/chengjiaming"

  # ――― Platform Specifics ――――――――――――――――――――――――――――――――――――――――――――――――――――――― #
  #
  #  If this Pod runs only on iOS or OS X, then specify the platform and
  #  the deployment target. You can optionally include the target after the platform.
  #

  # s.platform     = :ios
  # s.platform     = :ios, "5.0"

  #  When using multiple platforms
  # s.ios.deployment_target = "5.0"
  # s.osx.deployment_target = "10.7"
  # s.watchos.deployment_target = "2.0"
  # s.tvos.deployment_target = "9.0"


  # ――― Source Location ―――――――――――――――――――――――――――――――――――――――――――――――――――――――――― #
  #
  #  Specify the location from where the source should be retrieved.
  #  Supports git, hg, bzr, svn and HTTP.
  #

  s.source       = { :git => "http://EXAMPLE/demo.git", :tag => "#{s.version}" }


  # ――― Source Code ―――――――――――――――――――――――――――――――――――――――――――――――――――――――――――――― #
  #
  #  CocoaPods is smart about how it includes source code. For source files
  #  giving a folder will include any swift, h, m, mm, c & cpp files.
  #  For header files it will include any header in the folder.
  #  Not including the public_header_files will make all headers public.
  #

  s.source_files  = "Classes", "Classes/**/*.{h,m}"
  s.exclude_files = "Classes/Exclude"

  # s.public_header_files = "Classes/**/*.h"


  # ――― Resources ―――――――――――――――――――――――――――――――――――――――――――――――――――――――――――――――― #
  #
  #  A list of resources included with the Pod. These are copied into the
  #  target bundle with a build phase script. Anything else will be cleaned.
  #  You can preserve files from being cleaned, please don't preserve
  #  non-essential files like tests, examples and documentation.
  #

  # s.resource  = "icon.png"
  # s.resources = "Resources/*.png"

  # s.preserve_paths = "FilesToSave", "MoreFilesToSave"


  # ――― Project Linking ―――――――――――――――――――――――――――――――――――――――――――――――――――――――――― #
  #
  #  Link your library with frameworks, or libraries. Libraries do not include
  #  the lib prefix of their name.
  #

  # s.framework  = "SomeFramework"
  # s.frameworks = "SomeFramework", "AnotherFramework"

  # s.library   = "iconv"
  # s.libraries = "iconv", "xml2"


  # ――― Project Settings ――――――――――――――――――――――――――――――――――――――――――――――――――――――――― #
  #
  #  If your library depends on compiler flags you can set them in the xcconfig hash
  #  where they will only apply to your library. If you depend on other Podspecs
  #  you can include multiple dependencies to ensure it works.

  # s.requires_arc = true

  # s.xcconfig = { "HEADER_SEARCH_PATHS" => "$(SDKROOT)/usr/include/libxml2" }
  # s.dependency "JSONKit", "~> 1.4"

end
```

配置后的podspec文件
```
Pod::Spec.new do |s|

  #  项目名
  s.name         = "demo"
  #  版本号
  s.version      = "0.0.1"
  #  项目简介
  s.summary      = "A short description of demo."

  #  开源协议
  s.license      = "MIT (example)"
  #  作者
  s.author       = { "chengjiaming" => "chengjiaming@live.com" }
  #  源码地址
  s.source       = { :git => "http://EXAMPLE/demo.git", :tag => "#{s.version}" }

  #  匹配的源代码文件
  s.source_files  = "Classes", "Classes/**/*.{h,m}"
  #  匹配的资源文件
  s.resources = "Resources/*.png"

  # 依赖的系统framework
  s.frameworks  = "UIKit", "Foundation", "WebKit", "SystemConfiguration", "CoreText", "AVFoundation", "QuartzCore", "AddressBook"

  # 依赖的静态库
  s.libraries = "iconv", "xml2"

  # 是否arc
  s.requires_arc = true

  # 依赖的第三方库
  s.dependency "JSONKit", "~> 1.4"
  s.dependency "Bugly", "~> 2.4.7"
  s.dependency 'ZFPlayer', '~> 2.1.6'

end
```

终端中输入下列命令，验证podspec文件是否可用
```
pod spec lint
```

在主项目的Podfile文件中配置所依赖的各个子项目,如下所示：
```
platform :ios, '8.0'

target 'multi-ios' do
    
    # 默认master分支
    pod 'jsbridge', :git => 'git@crt-git.crb.com.cn:app/jsbridge.git'
    pod 'getui', :git => 'git@crt-git.crb.com.cn:app/getui.git'
    pod 'dns', :git => 'git@crt-git.crb.com.cn:app/dns.git'
    
    # 配置tag或分支
    pod 'platform', :git => 'git@crt-git.crb.com:app/platform.git' , tag: 'v2.9.0'
    pod 'members', :git => 'git@crt-git.crb.com:app/members.git' , tag: 'v2.9.0'
    pod 'goods', :git => 'git@crt-git.crb.com:app/goods.git' , tag: 'v2.9.0'
    pod 'finance', :git => 'git@crt-git.crb.com:app/fin.git' , branch: 'develop'

#    配置本地路径，方便本地调试
#    pod 'platform', :path => '../platform'
#    pod 'members', :path => '../members'
#    pod 'goods', :path => '../goods'
#    pod 'finance', :path => '../fin'

end
```

在项目构建前通过 pod update，下载集成所配置依赖的项目代码，项目模块化完成。
