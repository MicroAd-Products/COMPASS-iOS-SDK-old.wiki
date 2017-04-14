# COMPASS SDK (iOS) FAQ

## 困ったときの Q&A
**Q. 'Please set spotID as "CompassSDKInterstitialSpotID" in Info.plist.' というエラーが出て広告が表示されません.**

**A.** Info.plist で CompassSDKInterstitialSpotID が未設定です. CompassSDKInterstitialSpotID に COMPASS から発行された SPOT ID を設定してください.

**Q. 'Please set spotID as "CompassSDKInlineSpotID" in Info.plist.' というエラーが出て広告が表示されません.**

**A.** Info.plist で CompassSDKInlineSpotID が未設定です. CompassSDKInlineSpotID に COMPASS から発行された SPOT ID を設定してください.

**Q. UITableView に CompassView を入れました. 広告が表示されていますが広告をタップしても反応しません.**

**A.** UITableViewCell の contentView に入れてください. そして contentView の `userInteractionEnabled` プロパティを `NO` にしてください.

**Q. Swift プロジェクトにブリッジングヘッダファイルに入れましたが 'Bridging header does not exist' というメッセージが表示されました.**

**A.** ブリッジングヘッダファイルを .xcworkspace と .xcodeproj のディレクトリに配置してください.

例として, 下記のプロジェクトのディレクトリ構造です.

~~~
test
├── Header.h
├── test
└── test.xcodeproj
~~~

**Q. COMPASS SDK のバージョンをどう調べればいいですか?**

**A.** 2.0.2 以降, 下記の方法があります.

1. メソッドを実装
	
	CompassSDKInfo.h をインポートする
	
	```objectivec
	import CompassSDKInfo.h
	```
	
	そして, 以下のメソッドを呼び出す
	
	```objectivec
	[CompassSDKInfo getVersion];
	```
	
2. CLI

	```sh
	$ strings ${FILEPATH}/libCompassSDK.a | grep "COMPASS SDK Version"
	```

**Q. 'W/Ads: There was a problem getting an ad response. ErrorCode: 1' というエラーが出て広告が表示されません.**

**A.** AdMob の API リクエストパラメータに必要な AdUnitID が PublisherID になっています. 詳しくは [AdMob マニュアル](https://developers.google.com/android/reference/com/google/android/gms/ads/AdRequest#ERROR_CODE_INVALID_REQUEST) をご確認ください. 
