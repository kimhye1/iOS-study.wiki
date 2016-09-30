# CocoaPods이란?
Objective-C로 iOS나 OS X 앱을 만들 때 오픈소스를 사용하는 경우가 많다.<br> 
그런데 많은 오픈소스 들을 관리하는 작업은 쉽지가 않다. 수많은 오픈소스 라이브러리 들의 버전 업데이트가 될 때마다 일일이 수동으로 변경해주는 작업을 해주어야 하고,<br>
또 여러 프로젝트에서 공통으로 사용되는 라이브러리 묶음 들을 반복해서 불러 와야 하는 경우가 생길 수도 있기 때문이다.<br><br> 

수동으로 오픈 소스 버전관리를 해야하는 번거로움을 줄이고, 의존성 라이브러리가 중복되어 로딩 될 수 있는 문제를 해결해 줄 수 있는 툴로 등장한 것이 CocoaPods이다.<br>
CocoaPods란 Objective-C 오픈소스 라이브러리 매니저로, Jave의 Maven과 같이 여러 라이브러리 들을 이름과 버전으로 참조하여 프로젝트에 통합할 수 있는 구조를 제공해 준다.<br> 
CocoaPods를 이용해 주요 Objective-C 라이브러리의 이름과 버전을 파일에 기록해 두면 최신 소스 받아오기, 업데이트, 프로젝트에 추가하는 작업을 자동화 할 수 있다.<br>
즉 오픈소스 관리를 쉽게 해 준다.<br> 

# CocoaPods 사용하기
### 1. CocoaPods 설치
```
$ sudo gem install cocoapods
$ pod setup
```

### 2. Podfile 생성 및 프로젝트 설정 
```
platform :ios, '8.0'
target 'MyApp' do
  pod 'AFNetworking', '~> 2.6'
  pod 'ORStackView', '~> 3.0'
  pod 'SwiftyJSON', '~> 2.3'
end
```
첫번째 줄은 사용되는 플랫폼을 명시<br>
두번째 줄 부터는 내가 사용할 라이브러리의 이름, 버전을 의미한다. 
```
$ pod install
```
다음 명령어를 입력하면 Podfile을 참조하여 CocoaPods가 웹에 있는 해당 라이브러리를 다운로드 한다. <br>그리고 이 라이브러리들만 모아서 컴파일해주는 Xcode project를 추가로 포함한 Workspace 파일(.xcworkspace)을 생성해준다. <br><br>

```
#import <Reachability/Reachability.h>
```
Podfile에 포함된 라이브러리들은 이제 다음과 같이 시스템 라이브러리를 참조하듯이 사용할 수 있다. <br><br>

### 3. 업데이트 
```
$ pod update
```
내가 사용하는 라이브러리들이 업데이트 되면, Podfile을 열어서 버전을 수정해 주고난 다음 다음 명령어를 입력하면 된다. 
