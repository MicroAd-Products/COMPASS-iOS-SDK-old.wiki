## 開発環境

 * 対象OS  
iOS 8.0 以上

 * 最新のXcodeを使用

 * 利用フレームワーク
   * UIKit.framework
   * CoreLocation.framework
   * AdSupport.framework


## 実装手順

### CompassSDKとライブラリのインポート

 1. ダウンロードしたファイルを解凍する
 1. プロジェクトを右クリックし、「Add Files to “(プロジェクト名)” ...」を選択する
 ![import1](https://cloud.githubusercontent.com/assets/22636190/21413443/b6109158-c83a-11e6-90e1-da9bf78756e5.png)
 1. 1.で解凍したフォルダ内の、「CompassSDK」フォルダを選択する
 1. 「Copy items if needed」と「Create groups」にチェックをいれ、
 「Add」ボタンをクリックし、プロジェクトに追加する
 ![import2](https://cloud.githubusercontent.com/assets/22636190/21413438/b60d3922-c83a-11e6-933d-11f993c5c2ef.png)   
 1. 「CompassSDK」グループとそのグループの配下に以下のファイルが追加されたことを確認する
    * libCompassSDK.a
    * CompassView.h
    * CompassInterstitialView.h  
 ![import3](https://cloud.githubusercontent.com/assets/22636190/21413440/b60eb9a0-c83a-11e6-8ac2-5ccb0596fc0d.png)
 1. Projectnavigatorでプロジェクトを選択する
 1. 「Linked Frameworks and Libraries」を開き、＋ ボタンをクリックする
 1. 「Add Other」をクリックする  
 ![import4](https://cloud.githubusercontent.com/assets/22636190/21413441/b60f8402-c83a-11e6-9d84-fe02d64cf3a8.png)
 1. 4.で追加したフォルダ内の「libCompassSDK.a」を選択し、Openボタンをクリックする  
 ![import5](https://cloud.githubusercontent.com/assets/22636190/21413439/b60e1798-c83a-11e6-9ea3-119e213af1ab.png)
 1. 「AdSupport.framework」と「CoreLocation.framework」も追加する   
 ![import6](https://cloud.githubusercontent.com/assets/22636190/21413442/b6104978-c83a-11e6-93a8-97791338a96e.png)![import7](https://cloud.githubusercontent.com/assets/22636190/21413445/b62ccf3a-c83a-11e6-84d7-152e5efcdee8.png)
 1. 「Linked Frameworks and Libraries」に追加したライブラリと  
     フレームワークが追加されていることを確認する     
![import8](https://cloud.githubusercontent.com/assets/22636190/21413446/b62d2f52-c83a-11e6-9ee0-ca638a452d8f.png)

### SDKを使用するための設定

 1.  info.plistに以下の値を設定する　　
 
| キー                                | 型      | 値                                                                              　   |
|:-----------------------------------|:--------|:-------------------------------------------------------------------------------------|
| CompassSDKInlineSpotID             | String  | 管理画面にて発行されたインライン広告枠コード                                                |
| CompassSDKInterstitialSpotID       | String  | 管理画面にて発行されたインターステシャル広告枠コード <br>*インターステシャル広告を使用する場合に設定 | 
| CompassSDKLocationEnable           | Boolean | 広告表示に位置情報を利用するか <br> 利用する場合: YES<br> 利用しない場合: NO(デフォルト)        |
| CompassSDKInlineRotation           | Boolean | 広告のローテーションを行うか <br> 行う場合: YES<br> 行わない場合: NO(デフォルト)               |
| NSLocationWhenInUseUsageDescription| String  | 位置情報取得の許可を求めるためのメッセージ<br> * 位置情報を連携させる場合は、必須                |
| NSLocationAlwaysUsageDescription   | String  | 位置情報取得の許可を求めるためのメッセージ<br> * 位置情報を連携させる場合は、必須                |

![setting1](https://cloud.githubusercontent.com/assets/22636190/21413455/b6503d58-c83a-11e6-86a8-0d9bc708a841.png)


### インライン広告設定手順
 1. 広告を表示させたい位置に、Viewを挿入する
 1. 「CompassView.h」インポート文を追加
    <html>
　	<pre>#import "CompassView.h"</pre>
	</html>
 1. 変数を宣言
     <html>
　	<pre>@property (nonatomic,retain) CompassView *compassView;</pre>
	</html>
 1. 1.で挿入したViewを読み込み、初期化する
 	<html>
　	<pre>self.compassView = [[CompassView alloc] initWithUIView:self.inlineUIView];</pre>
	</html>
 1. CompassViewインスタンスからloadメソッドを呼び出す
 	<html>
　	<pre>[self.compassView load];</pre>
	</html>
	(表示する広告をinfo.plistに設定しているもの以外にしたい場合は、以下のように記載する)
	 <html>
　	<pre>[self.compassView load:@"表示する広告のspotID"];</pre>
	</html>
 1. 必要に応じてデリゲートメソッドを実装する
 1. 広告の再読み込みを行う場合、以下の処理を追加する。
  	<html>
　	<pre>[self.compassView reload];</pre>
	</html>
	(表示する広告をinfo.plistに設定しているもの以外にしたい場合は、以下のように記載する)
	<html>
　	<pre>[self.compassView reload:@"表示する広告のspotID"];</pre>
	</html>

### インライン広告表示例
 
 * 縦表示
 
![inlinesample1](https://cloud.githubusercontent.com/assets/22636190/21413447/b62dccdc-c83a-11e6-8359-ac0ed4266bc3.jpg)

 * 横表示
 
![inlinesample2](https://cloud.githubusercontent.com/assets/22636190/21413449/b63316a6-c83a-11e6-8139-d16c932fe68f.jpg)

 
### インライン広告クラス詳細
 
 * メソッド一覧
 
 | メソッド名             |引数              | 引数概要                                         | 戻り値 |概要                                                                    |
 |:---------------------|:----------------|:------------------------------------------------|:------|:-----------------------------------------------------------------------|
 | initWithUIView       |(UIView*)view    | 広告を表示するview                                | id    |広告を表示するViewを指定して初期化                                            |
 | load                 |-                |-                                                |void   |広告の読み込み<br>info.plistに設定している広告を表示する                       |
 | load                 |(NSString)spotID |表示したい広告のspotID                              |void   |広告の読み込み<br>引数で指定した広告を表示させる                               |
 | deallocAdvertisement |-                |-                                                |void   |広告の割り当てを解除する                                                    |
 | reload               |-              　|-                                                |void    |広告の再読み込み<br>info.plistに設定している広告を表示する                     |
 | reload               |(NSString)spotID |表示したい広告のspotID                              |void   |広告の再読み込み<br>引数で指定した広告を表示させる                              |
 | requestLocation      |(BOOL)isAlways   |常に位置情報を取得するか<br>YES :行う<br> NO:行わない  |void   |位置情報の許可ダイアログを表示<br> *広告でのみ位置情報を取得させる場合に呼び出しが必要|
 
 * デリゲートメソッド
 
 | メソッド名              |引数                               | 引数概要              |概要                                       |
 |:----------------------|:---------------------------------|:---------------------|:------------------------------------------|
 | isLoadCompassSuccess |(NSInteger)tag                     |ビューのタグ            |広告のロード成功                              |
 | isShowCompass        |(NSInteger)tag                     |ビューのタグ            |広告の表示完了                               |
 | isLoadCompassFailure |(NSInteger)tag<br>(NSError * )error|ビューのタグ<br>エラー情報|広告のロード失敗 <br>* エラーの内訳は、下表を参照 |
 
 * エラー情報概要
  
 | NSError 変数名・キー名          |概要                                       |
 |:------------------------------|:-----------------------------------------|
 |Domain                         |エラードメイン<br>CVErrorDomainで固定         |
 |Code                           |エラーコード <br> * 各概要については、下表を参照 |
 |UserInfo                       |エラー情報詳細                               |
 |　NSLocalizedDescription       |エラー概要（英語）                            |
 |　NSLocalizedRecoverySuggestion|復旧方法（英語）                             |
 |　CVSuperError                 |ラップした元のNSErrorクラス                   |
    
 * エラーコード概要
 
 | エラーコード                   |概要                                     |
 |:-----------------------------|:---------------------------------------|
 |CVErrorCodeFailureHttp        |HTTP通信によるエラー<br>数秒後にリトライを行う|
 |CVErrorCodeFailureHttpNoRetry |HTTP通信によるエラー<br>リトライは行わない   |
 |CVErrorCodeFailureRtb         |RTB失敗によるエラー                       |
 |CVErrorCodeInvalidDisplayType |表示種別不正によるエラー                    |
 |CVErrorCodeFailureLocation    |位置情報取得失敗によるエラー                |
 |CVErrorCodeErrorSystem        |システムエラー                            |
   	
### インターステシャル広告設定手順

インターステシャル広告を使用する場合に設定する  

* ViewController内で実装する場合

  1. 「CompassInterstitialView.h」のインポート文を追加する
    <html>
　	<pre>#import "CompassInterstitialView.h"</pre>
	</html>
 
  1. 変数を宣言
     <html>
　	<pre>@property (nonatomic,retain) CompassInterstitialView *compassInterstitialView;</pre>
	</html>
  1. CompassInterstitialView を呼び出す
 	<html>
　	<pre>self.compassInterstitialView = [CompassInterstitialView sharedManager];</pre>
	</html>
  1. 必要に応じてデリゲートメソッドを実装する
  1. CompassInterstitialViewインスタンスからshowAdメソッドを呼び出し、  
 インタースティシャル広告を表示する。
  	<html>
　	<pre>[self.compassInterstitialView showAd];</pre>
	</html>
	(表示する広告をinfo.plistに設定しているもの以外に変更したい場合は、以下のように記載する)
	 <html>
　	<pre>[self.compassInterstitialView showAd:@"表示する広告のspotID"];</pre>
	</html>
	
 * AppDelegate内で実装する場合
   1. 「CompassInterstitialView.h」のインポート文を追加する
    <html>
　	<pre>#import "CompassInterstitialView.h"</pre>
	</html>
   1. showAdメソッドを呼び出し、インタースティシャル広告を表示する。
   	<html>
　	<pre>[[CompassInterstitialView sharedManager] showAd];</pre>
	</html>
	
	
### インターステシャル広告表示例
 
 * 縦表示
 
![interstitialsample2](https://cloud.githubusercontent.com/assets/22636190/21413450/b634f20a-c83a-11e6-8fba-ce8f53057aa0.jpg)


 * 横表示
 
![interstitialsample2](https://cloud.githubusercontent.com/assets/22636190/21413450/b634f20a-c83a-11e6-8fba-ce8f53057aa0.jpg)


### インターステシャル広告クラス詳細
 
 * メソッド一覧
 
 | メソッド名         |引数             | 引数概要                                          | 戻り値                   |概要                                                                     |
 |:-----------------|:----------------|:------------------------------------------------|:------------------------|:------------------------------------------------------------------------|
 | sharedManager    |-                |-                                                |CompassInterstitialView  |CompassInterstitialViewを<br>返すメソッド(シングルトン)                      | 
 | setTag           |(NSInteger)tag   | 設定するタグ                                      |void                     |タグの設定                                                                | 
 | showAd           |-                |-                                                |void                     |インタースティシャル広告の表示<br>info.plistに設定している広告を表示する           |
 | showAd           |(NSString)spotID |表示したい広告のspotID                              |void                     |インタースティシャル広告の表示<br>引数で指定した広告を表示させる                   |
 | requestLocation  |(BOOL)isAlways   |常に位置情報を取得するか<br>YES :行う<br> NO:行わない  |void                     |位置情報の許可ダイアログを表示<br> *広告でのみ位置情報を取得させる場合に呼び出しが必要 |
 
 * デリゲートメソッド
 
 | メソッド名              |引数                                | 引数概要              |概要                                       |
 |:----------------------|:----------------------------------|:---------------------|:-----------------------------------------|
 | isLoadCompassSuccess  |(NSInteger)tag                     |ビューのタグ            |広告のロード成功                             | 
 | isLoadCompassFailure  |(NSInteger)tag<br>(NSError * )error|ビューのタグ<br>エラー情報|広告のロード失敗 <br>* エラーの内訳は、下表を参照|
 | isShowCompass         |(NSInteger)tag                     |ビューのタグ            |広告の表示完了                              |
 | isDismissCompass      |(NSInteger)tag                     |ビューのタグ            |広告の非表示完了                             |
 
 * エラー情報概要
  
 | NSError 変数名・キー名          |概要                                       |
 |:------------------------------|:-----------------------------------------|
 |Domain                         |エラードメイン<br>CVErrorDomainで固定         |
 |Code                           |エラーコード <br> * 各概要については、下表を参照 |
 |UserInfo                       |エラー情報詳細                               |
 |　NSLocalizedDescription       |エラー概要（英語）                            |
 |　NSLocalizedRecoverySuggestion|復旧方法（英語）                             |
 |　CVSuperError                 |ラップした元のNSErrorクラス                   |
    
 * エラーコード概要
 
 | エラーコード                   |概要                                     |
 |:-----------------------------|:---------------------------------------|
 |CVErrorCodeFailureHttp        |HTTP通信によるエラー<br>数秒後にリトライを行う|
 |CVErrorCodeFailureHttpNoRetry |HTTP通信によるエラー<br>リトライは行わない   |
 |CVErrorCodeFailureRtb         |RTB失敗によるエラー                       |
 |CVErrorCodeInvalidDisplayType |表示種別不正によるエラー                   |
 |CVErrorCodeFailureLocation    |位置情報取得失敗によるエラー                |
 |CVErrorCodeErrorSystem        |システムエラー                            |
 |CIVErrorCodeFailureShow       |インタースティシャル広告表示失敗によるエラー   |


### Objectivie-Cのサンプル

![samplecode](https://cloud.githubusercontent.com/assets/22636190/21413452/b64b9c80-c83a-11e6-883e-0f81eb2aa757.png)

### Swiftで開発する場合
CompassSDKとライブラリのインポート後に、以下の処理を行う
 
 1. 「File」→「New」から「File...」を選択する  
 ![swift1](https://cloud.githubusercontent.com/assets/22636190/21413457/b6564928-c83a-11e6-821b-5eaea5c845b3.png)
 1. 「Header File」を選択し、「Next」を押下する  
 ![swift2](https://cloud.githubusercontent.com/assets/22636190/21413456/b655988e-c83a-11e6-80ff-47a9243c8e95.png)
 1. 適当なファイル名を入力し、「Create」を押下し、ファイルを生成する  
 ![swift3](https://cloud.githubusercontent.com/assets/22636190/21413458/b66a09ea-c83a-11e6-8591-014d075dafb4.png)
 1. Projectnavigatorでプロジェクトを選択する  
 1. 「Swift Compile - Code Generation」を開く  
 1. 「Objective-C Bridging Header」に3.で生成したファイル名を入力する  
 ![swift4](https://cloud.githubusercontent.com/assets/22636190/21413459/b66d8d86-c83a-11e6-9b6c-81e01b46963d.png)
 1. 3.で作成したファイルを開き、以下のコードを追加する   
   	<html>
　	<pre>
	 #import "CompassView.h"
	 #import "CompassInterstitialView.h"
	</pre>
	</html> 
 ![swift5](https://cloud.githubusercontent.com/assets/22636190/21413460/b6728dcc-c83a-11e6-9ebe-0cc6b58c14e1.png)

### Swiftのサンプル

![sampleswift](https://cloud.githubusercontent.com/assets/22636190/21413454/b64ee570-c83a-11e6-8af3-3f8df476d27f.png)

***

![samplecode2](https://cloud.githubusercontent.com/assets/22636190/21413453/b64c74c0-c83a-11e6-9721-4664f01bf583.png)

## その他
- UITableView内に広告を組み込む場合
    - UITableViewCell.ContentViewをご利用ください
    - contentView.userInteractionEnabledをfalseにすることで広告TAPイベントが有効となります