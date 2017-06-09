# COMPASS SDK for iOS 

## 開発環境

 * 対象 OS  
iOS 8.0 以上

 * 最新の Xcode を使用

 * 利用フレームワーク
   * UIKit.framework
   * AdSupport.framework
   * CoreLocation.framework (位置情報サービスを利用する場合)
   * GoogleMobileAds.Framework (AdMob Mediation を利用する場合)
 
 * サードパーティーライブラリ管理
 	* CocoaPods (GoogleMobleAds を導入するため)

## 実装手順

### COMPASS SDK を導入する

ダウンロードしたファイルを解凍し, COMPASS SDK と COMPASS SDK が利用しているライブラリーを導入する.

1. 導入後, `Configurations` 画面で利用しているビルドスキームをコピーする.
2. コピーしたスキームを `Production` にリネームする.
3. ビルド設定画面 (プロダクトメニュー → `Scheme` → `Edit Scheme`) を開いて `Run` と `Archive` の `Build Configuration` 項目では`Production` スキームを設定する.
4. Info.plist に COMPASS プロパティを読み込むため下記ような設定を追加する.

	~~~
	    <key>CompassConfiguration</key>
	    <string>${CONFIGURATION}</string>
	~~~

![import COMPASSDK](images/01-import-build-config.gif)

### SDK を使用するための設定

 1. Info.plist に追加するプロパティは以下を参照.　　
 
| キー                                | 型      | 値                                                                              　   |
|:-----------------------------------|:--------|:-------------------------------------------------------------------------------------|
| CompassSDKInlineSpotID             | String  | 管理画面にて発行されたインライン広告枠コード <br>インライン広告を使用する場合に設定                                               |
| CompassSDKInterstitialSpotID       | String  | 管理画面にて発行されたインタースティシャル広告枠コード <br>インタースティシャル広告を使用する場合に設定 | 
| CompassSDKLocationEnable           | Boolean | 広告表示に位置情報を利用するか <br> 利用する場合: YES<br> 利用しない場合: NO (デフォルト)        |
| CompassSDKInlineRotation           | Boolean | 広告のローテーションを行うか <br> 行う場合: YES<br> 行わない場合: NO (デフォルト)               |
| NSLocationWhenInUseUsageDescription| String  | 位置情報取得の許可を求めるためのメッセージ<br> 位置情報を連携させる場合は必須                |
| NSLocationAlwaysUsageDescription   | String  | 位置情報取得の許可を求めるためのメッセージ<br> 位置情報を連携させる場合は必須                |

例：

~~~objectivec
	<key>CompassSDKInlineRotation</key>
	<false/>
	<key>CompassSDKInlineSpotID</key>
	<string></string>
	<key>CompassSDKInterstitialSpotID</key>
	<string></string>
	<key>CompassSDKLocationEnabled</key>
	<false/>
	<key>NSLocationAlwaysUsageDescription</key>
	<string>Location Always?</string>
	<key>NSLocationWhenInUseUsageDescription</key>
	<string>Location WhenInUse?</string>
~~~

### インライン広告設定

CompassView を実装するクラスのヘッダファイルに CompassView をインポートする.

~~~objectivec
	#import "CompassView.h"
~~~

CompassView のプロトコルメソッドを実装する場合, ヘッダファイルにあるインターフェースで宣言する.

~~~objectivec
	@interface ViewController : UIViewController <CompassViewDelegate>
~~~

CompassView を実装するクラスのインターフェースの中に CompassView を宣言する.

~~~objectivec
    @property (nonatomic, retain) CompassView *compassView;
    // Storyboard で UIView のインスタンス生成する
    @property (weak, nonatomic) IBOutlet UIView *inlineUIView;
~~~

CompassView を実装するインプレメンテーションクラスの中に CompassView のインスタンスを生成して必要なプロパティを定義する.

~~~objectivec
    self.compassView = [[CompassView alloc] initWithUIView:self.inlineUIView];
    // プロトコルメソッドを使う時, デリゲートをアサインする.
    [self.compassView setDelegate:self];
    // ビューの番号を設定する
    [self.compassView setTag:1];
    // 位置情報サービスへのリクエスト
    [self.compassView requestLocation:YES]; 
    // 広告をロードする
    [self.compassView load];
~~~

#### インライン広告クラス詳細
 
 * メソッド一覧
 
 | メソッド名             |引数              | 引数概要                                         | 戻り値 |概要                                                                    |
 |:---------------------|:----------------|:------------------------------------------------|:------|:-----------------------------------------------------------------------|
 | initWithUIView       |(UIView *)view    | 広告を表示するview                                | id    |広告を表示する View を指定して初期化                                            |
 | load                 |-                |-                                                |void   |広告の読み込み Info.plist に<br>設定している広告を表示する                       |
 | load                 |(NSString *)spotID |表示したい広告のspotID                              |void   |広告の読み込み<br>引数で指定した広告を表示させる                               |
 | deallocAdvertisement |-                |-                                                |void   |広告の割り当てを解除する                                                    |
 | reload               |-              　|-                                                |void    |広告の再読み込み Info.plist に<br>設定している広告を表示する                     |
 | reload               |(NSString *)spotID |表示したい広告のspotID                              |void   |広告の再読み込み<br>引数で指定した広告を表示させる                              |
 | requestLocation      |(BOOL)shouldRequestLocationRepeatedly   |常に位置情報を取得するか<br>YES :行う<br> NO:行わない  |void   |位置情報の許可ダイアログを表示<br> 広告でのみ位置情報を取得させる場合に呼び出しが必要|
 
 * プロトコルメソッド (任意)
 
 | メソッド名              |引数                               | 引数概要              |概要                                       |
 |:----------------------|:---------------------------------|:---------------------|:------------------------------------------|
 | isLoadCompassSuccess |(NSInteger)tag                     |ビューのタグ            |広告のロード成功                              |
 | isShowCompass        |(NSInteger)tag                     |ビューのタグ            |広告の表示完了                               |
 | isLoadCompassFailure |(NSInteger)tag<br>(NSError *)error |ビューのタグ<br>エラー情報|広告のロード失敗 <br> エラーの内訳は下表を参照 |
 
 * エラー情報概要
  
 | NSError 変数名・キー名          |概要                                       |
 |:------------------------------|:-----------------------------------------|
 |Domain                         |エラードメイン<br>CVErrorDomain で固定        |
 |Code                           |エラーコード <br> 各概要については下表を参照     |
 |UserInfo                       |エラー情報詳細                               |
 |　NSLocalizedDescription       |エラー概要 (英語)                            |
 |　NSLocalizedRecoverySuggestion|復旧方法 (英語)                             |
 |　CVSuperError                 |ラップした元の NSError クラス                 |
    
 * エラーコード概要
 
 | エラーコード                   |概要                                     |
 |:-----------------------------|:---------------------------------------|
 |CVErrorCodeFailureHttp        |HTTP 通信によるエラー<br>数秒後にリトライを行う|
 |CVErrorCodeFailureHttpNoRetry |HTTP 通信によるエラー<br>リトライは行わない   |
 |CVErrorCodeFailureRtb         |RTB 失敗によるエラー                       |
 |CVErrorCodeInvalidDisplayType |表示種別不正によるエラー                    |
 |CVErrorCodeFailureLocation    |位置情報取得失敗によるエラー                 |
 |CVErrorCodeErrorSystem        |システムエラー                             |

![Obj-C-CompassView](images/02-compassinline.gif)
   	
### インタースティシャル広告設定

CompassInterstitial を実装するクラスのヘッダファイルに CompassInterstitial をインポートする.

~~~objectivec
	#import <UIKit/UIKit.h>
	#import "CompassInterstitial.h"
	#import "CompassInterstitialDelegate.h"
~~~

CompassInterstitial のプロトコルメソッドを実装する場合, ヘッダファイルにあるインターフェースで宣言する.

~~~objectivec
	@interface ViewController : UIViewController <CompassInterstitialDelegate>
~~~

CompassInterstitial を実装するクラスのインターフェースの中に CompassInterstitial を宣言する.

~~~objectivec
    @property (nonatomic, retain) CompassInterstitial *compassInterstitialVC;
~~~

CompassInterstitial を実装するインプレメンテーションクラスの中に CompassInterstitial のインスタンスを生成して必要なプロパティを定義する.

~~~objectivec
    self.compassInterstitialVC = [[CompassInterstitial alloc]initWithSpotId:NULL];
    // プロトコルメソッドを使う時, デリゲートをアサインする.
    [self.compassInterstitialVC setDelegate:self];
    // 広告をリクエストする
    [self.compassInterstitialVC requestAd];
~~~

位置情報を使う場合

~~~objectivec
    self.compassInterstitialVC = [[CompassInterstitial alloc]initWithSpotId:NULL];
    // プロトコルメソッドを使う時, デリゲートをアサインする.
    [self.compassInterstitialVC setDelegate:self];
    // 広告をリクエストする
    [self.compassInterstitialVC requestAdUseLocation:YES];
~~~

表示する場合

~~~objectivec
	[self.compassInterstitialVC presentCompassInterstitialFromParentViewController:self];
~~~

CompassInterstitial のインスタンスが一回しか使えません. 広告を複数回表示する場合は `didDismissCompassInterstitial` というプロトコルメソッドの中で新しいインスタンスを作成してください.

#### インタースティシャル広告クラス詳細
 
 * メソッド一覧
	<table>
		<thead>
			<tr>
				<th>メソッド名</th>
				<th>引数</th>
				<th>引数概要</th>
				<th>戻り値</th>
				<th>概要</th>
			</tr>
		</thead>
		<tbody>
			<tr>
				<td>initWithSpotId:</td>
				<td>spotId</td>
				<td>COMPASS 管理画面で発行されて広告 ID の文字列</td>
				<td>CompassInterstitial</td>
				<td>SpotId を定義して初期化した CompassInterstitial のインスタンス</td>
			</tr>
			<tr>
				<td>requestAd</td>
				<td>-</td>
				<td>-</td>
				<td>-</td>
				<td>インタースティシャル広告をリクエストする</td>
			</tr>
			<tr>
				<td>requestAdUseLocation</td>
				<td>shouldRequestLocationRepeatedly</td>
				<td>常に位置情報を取得するか<br>YES: 行う<br>NO: 行わない</td>
				<td>-</td>
				<td>位置情報の許可ダイアログを表示<br> 広告でのみ位置情報を取得させる場合に呼び出しが必要</td>
			</tr>
			<tr>
			<td>presentCompassInterstitialFromParentViewController:</td>
				<td>parentViewController</td>
				<td>インタースティシャルビューを表示する ViewController</td>
				<td>-</td>
				<td>インタースティシャル広告を表示する</td>
			</tr>
			<tr>
				<td>isInterstitialLoaded</td>
				<td>-</td>
				<td>-</td>
				<td>YES: ロードが完了<br>NO: ロードが未完了</td>
				<td>広告のロードが完了になったかどうか</td>
			</tr>
		</tbody>
	</table>
 
 * 必須のプロトコルメソッド
	<table>
		<thead>
			<tr>
				<th>メソッド名</th>
				<th>引数</th>
				<th>引数概要</th>
				<th>概要</th>
			</tr>
		</thead>
		<tbody>
			<tr>
				<td>didDismissCompassInterstitial:</td>
				<td>compassInterstitial</td>
				<td>閉じた CompassInterstitial のインスタンス</td>
				<td>インタースティシャル広告の非表示完了</td>
			</tr>
		</tbody>
	</table>

 * 任意のプロトコルメソッド
 
	<table>
	    <thead>
	        <tr>
	            <th>メソッド名</th>
	            <th>引数</th>
	            <th>引数概要</th>
	            <th>概要</th>
	        </tr>
	    </thead>
	    <tbody>
	        <tr>
	            <td>compassInterstitialDidLoad:</td>
	            <td>compassInterstitial</td>
	            <td> 読み込む CompassInterstitial のインスタンス</td>
	            <td>広告のロード成功</td>
	        </tr>
	        <tr>
	            <td>willPresentCompassInterstitial:</td>
	            <td>compassInterstitial</td>
	            <td>表示する CompassInterstitial のインスタンス</td>
	            <td>広告を表示する</td>
	        </tr>
	        <tr>
	            <td>didPresentCompassInterstitial:</td>
	            <td>compassInterstitial</td>
	            <td>表示した CompassInterstitial のインスタンス</td>
	            <td>広告の表示完了</td>
	        </tr>
	        <tr>
	            <td>willDismissCompassInterstitial:</td>
	            <td>compassInterstitial</td>
	            <td>閉じる CompassInterstitial のインスタンス</td>
	            <td>広告を非表示する</td>
	        </tr>
	        <tr>
	            <td>compassInterstitialWasClicked:</td>
	            <td>compassInterstitial</td>
	            <td>タップした CompassInterstitial のインスタンス</td>
	            <td>広告をタップした</td>
	        </tr>
	        <tr>
	            <td>compassInterstitialDidFailToLoad:withNSError:</td>
	            <td>compassInterstitial,<br>error</td>
	            <td>読み込む CompassInterstitial のインスタンス,<br>エラー情報</td>
	            <td>広告のロード失敗</td>
	        </tr>
	    </tbody>
	</table>
 
 * エラー情報概要
  
 | NSError 変数名・キー名          |概要                                       |
 |:------------------------------|:-----------------------------------------|
 |Domain                         |エラードメイン<br>CVErrorDomain で固定       |
 |Code                           |エラーコード <br> 各概要については下表を参照    |
 |UserInfo                       |エラー情報詳細                              |
 |　NSLocalizedDescription       |エラー概要 (英語)                           |
 |　NSLocalizedRecoverySuggestion|復旧方法 (英語)                             |
 |　CVSuperError                 |ラップした元の NSError クラス                 |
    
 * エラーコード概要
 
 | エラーコード                   |概要                                     |
 |:-----------------------------|:---------------------------------------|
 |CVErrorCodeFailureHttp        |HTTP 通信によるエラー<br>数秒後にリトライを行う|
 |CVErrorCodeFailureHttpNoRetry |HTTP 通信によるエラー<br>リトライは行わない   |
 |CVErrorCodeFailureRtb         |RTB 失敗によるエラー                       |
 |CVErrorCodeInvalidDisplayType |表示種別不正によるエラー                    |
 |CVErrorCodeFailureLocation    |位置情報取得失敗によるエラー                 |
 |CVErrorCodeErrorSystem        |システムエラー                             |
 |CIVErrorCodeFailureShow       |インタースティシャル広告表示失敗によるエラー    |

![Obj-C-CompassInterstitial](images/03-compassinterstitial.gif)

### AdMob Mediation を使う場合
事前

* COMPASS SDK をインポート
* COMPASS SDK ビルド設定
* Info.plist に COMPASS SDK の設定を追加
* CocoaPods で GoogleMobileAds SDK をインストールする
* AdMob 管理画面でアプリを登録

#### GoogleMobileAds SDK をインストールする

CocoaPods をインストールしていない場合, ターミナルで下のコマンドを実行する. 
(参考： [CocoaPods](https://cocoapods.org))

~~~
    $ sudo gem install cocoapods
~~~

CocoaPods のインストール完了後, GoogleMobileAds を導入する.

ターミナルで以下のコマンドを実行する.

Podfile を作成する.

~~~
    $ pod init
~~~

Xcode で Podfile を開く.

~~~
    $ open -a Xcode Podfile
~~~

Xcode で開いた Podfile に 以下を追加する.

~~~
    pod 'Google-Mobile-Ads-SDK'
~~~

Podfile を保存して閉じる.

GoogleMobileAds を導入する.

~~~
    $ pod install
~~~

![install CocoaPods](images/04-install-cocoapods.gif)

**AdMob Mediation を使う場合 .xcodeproj ではなく CocoaPods で生成された .xcworkspace を使う.**

#### AdMob 管理画面場でカスタムイベントを作成

![add Custom Event](images/05-customevent.png)

 
| 項目                   |値                                  |
|:----------------------|:-----------------------------------|
|Class Name             |CompassCustomEventBanner (バナー) <br> CompassCustomEventInterstitial (インタースティシャル)  |
|Label                  |AdMob のリポートに使うラベル (変更不可能)　　 |
|Parameter              |COMPASS 管理画面で発行された広告枠 ID      |


#### バナーのカスタムイベントを実装する場合

GoogleMobileAds をインポートする.

~~~objectivec
    @import GoogleMobileAds;
~~~


GADBannerView のデリゲートを使うする時, 宣言する.

~~~objectivec
    @interface ViewController : UIViewController <GADBannerViewDelegate> {
        .
        .
        .
    }
~~~

GADBannerView を実装するクラスの中に宣言する

~~~objectivec
    // StoryBoard や xib ファイルから GADBannerView のインスタンス生成
    @property (weak, nonatomic) IBOutlet GADBannerView *customEventBanner;
~~~

GADBannerView のインスタンスを生成し, プロパティを定義する.

~~~objectivec
    GADRequest *bannerRequest = [GADRequest request];
    self.customEventBanner.adUnitID = customEventBannerAdUnitID;
    self.customEventBanner.adSize = kGADAdSizeBanner;
    self.customEventBanner.rootViewController = self;
    self.customEventBanner.delegate = self;
    [self.customEventBanner loadRequest:bannerRequest];
~~~

GADBannerView の詳しいことは [Firebase のバナー](https://firebase.google.com/docs/admob/ios/banner)へ

#### インタースティシャルのカスタムイベントを実装する場合

GoogleMobileAds をインポートする.

~~~objectivec
    @import GoogleMobileAds
~~~

GADInterstitial のデリゲートを使うする時, 宣言する.

~~~objectivec
    @interface ViewController : UIViewController <GADInterstitialDelegate> {
        .
        .
        .
    }
~~~

GADInterstitial を実装するクラスの中に宣言する

~~~objectivec
    // StoryBoard や xib ファイルから GADInterstitial のインスタンス生成
    @property (weak, nonatomic) IBOutlet UIButton *showInterstitialButton;
    @property (nonatomic, strong) GADInterstitial *customEventInterstitial;
~~~

GADInterstitial のインスタンスを生成し, プロパティを定義する. GADInterstitial のインスタンスは一回しか使いないため, GADInterstitial ビューが閉じた場合に GADInterstitial のインスタンスを再度生成すること.

~~~objectivec
- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view, typically from a nib.

    //GADInterstitial
    [self requestGADCustomEventInterstitial];

- (IBAction)showInterstitial:(id)sender {
    if (self.customEventInterstitial.isReady) {
        [self.customEventInterstitial presentFromRootViewController:self];
    }
}
    
#pragma mark GADInterstitial Delegate Methods
- (void)interstitialDidDismissScreen:(GADInterstitial *)ad {
    [self requestGADCustomEventInterstitial];
}
~~~

![ObjC-COMPASS-AdMob](images/06-admob.gif)

GADInterstitial の詳しいことは [Firebase のインタースティシャル](https://firebase.google.com/docs/admob/ios/interstitial)へ


### Swift で開発する場合
COMPASS SDK とライブラリのインポートしビルド設定を行った後に, "Bridging header" ファイルを作成する. ("Bridging Header" ファイルが .xcodeproj または .xcworkspace の同じディレクトリに配置する.)

"Bridging header" ファイルに以下のコードを追加する

~~~swift
	#import <UIKit/UIKit.h>
	// CompassView API を使う場合
	#import "CompassView.h"
	// CompassInterstitial API を使う場合
	#import "CompassInterstitial.h"
	// CompassInterstitial プロトコルメソッドを使う場合
	#import "CompassInterstitialDelegate.h"
~~~

### インライン広告設定

CompassView のプロトコルメソッドを実装する場合, 宣言する.

~~~swift
	class ViewController: UIViewController, CompassViewDelegate
~~~

CompassView を実装するクラスの中に CompassView を宣言する.

~~~swift
    @IBOutlet weak var inlineView: UIView!
    var inline: CompassView?
~~~

CompassView を実装するメソッドの中に CompassView のインスタンスを生成して必要なプロパティを定義する.

~~~swift
    inline = CompassView.init(uiView: inlineView)
    // プロトコルメソッドを使う時, デリゲートをアサインする.
    inline?.delegate = self
    // 広告をロードする
    inline?.load()
~~~

![Swift-CompassView](images/07-swift-compassinline.gif)

#### インタースティシャル広告設定

CompassInterstitial のプロトコルメソッドを実装する場合, 宣言する.

~~~swift
	class ViewController: UIViewController, CompassInterstitialDelegate
~~~

CompassInterstitial を実装するクラスの中に CompassInterstitial を宣言する.

~~~swift
    var interstitial : CompassInterstitial?
~~~

CompassInterstitial を実装するメソッドの中に CompassInterstitial のインスタンスを生成して必要なプロパティを定義する.

~~~swift
    interstitial = CompassInterstitial.init(spotId: nil)
    // プロトコルメソッドを実装する時, デリゲートをアサインする.
    interstitial?.delegate = self
    // 広告をリクエストする
    interstitial?.requestAd()
~~~

位置情報を使う場合

~~~swift
    interstitial = CompassInterstitial.init(spotId: nil)
    // プロトコルメソッドを実装する時, デリゲートをアサインする.
    interstitial?.delegate = self
    // 広告をリクエストする
    interstitial?.requestAdUseLocation(true)
~~~

表示する場合

~~~swift
	interstitial?.present(fromParentViewController: self)
~~~

CompassInterstitial のインスタンスが一回しか使えません. 広告を複数回表示する場合は `didDismiss()` というプロトコルメソッドの中で新しいインスタンスを作成してください.

![Swift-CompassInterstitial](images/08-swift-compassinterstitial.gif)
 
### AdMob Mediation を使う場合
事前

* COMPASS SDK をインポート
* COMPASS SDK ビルド設定
* Info.plist に COMPASS SDK の設定を追加
* CocoaPods で GoogleMobileAds SDK をインストールする
* AdMob 管理画面でアプリを登録

#### GoogleMobileAds SDK をインストールする

CocoaPods をインストールしていない場合, ターミナルで下のコマンドを実行する. 
(参考： [CocoaPods](https://cocoapods.org))

~~~
    $ sudo gem install cocoapods
~~~

CocoaPods のインストール完了後, GoogleMobileAds を導入する.

ターミナルで以下のコマンドを実行する.

Podfile を作成する.

~~~
    $ pod init
~~~

Xcode で Podfile を開く.

~~~
    $ open -a Xcode Podfile
~~~

Xcode で開いた Podfile に 以下を追加する.

~~~
    pod 'Google-Mobile-Ads-SDK'
~~~

Podfile を保存して閉じる.

GoogleMobileAds を導入する.

~~~
    $ pod install
~~~

![install CocoaPods](images/04-install-cocoapods.gif)

**AdMob Mediation を使う場合 .xcodeproj ではなく CocoaPods で生成された .xcworkspace を使う.**

### AdMob 管理画面場でカスタムイベントを作成

![Add Custom Event](images/05-customevent.png)

 
| 項目                   |値                                  |
|:----------------------|:-----------------------------------|
|Class Name             |CompassCustomEventBanner (バナー) <br> CompassCustomEventInterstitial (インタースティシャル)  |
|Label                  |AdMob のリポートに使うラベル(変更不可能)　　|
|Parameter              |COMPASS 管理画面で発行された広告枠 ID     |


#### バナーのカスタムイベントを実装する場合

GoogleMobileAds をインポートする

~~~swift
    import GoogleMobileAds
~~~


GADBannerView のデリゲートを使うする時, 下記を宣言する.

~~~swift
    class ViewController: UIViewController, GADBannerViewDelegate {
        .
        .
        .
    }    
~~~

GADBannerView を実装するクラスの中に宣言する.

~~~swift
    // StoryBoard や xib ファイルからインスタンス生成
    @IBOutlet weak var customEventBanner: GADBannerView!
~~~

GADBannerView のインスタンスを生成し, プロパティを定義する.

~~~swift
    self.customEventBanner.adUnitID = "ca-app-pub-6044252762240745/2111939912"
    self.customEventBanner.delegate = self
    self.customEventBanner.rootViewController = self
    self.customEventBanner.load(GADRequest())
~~~

GADBannerView の詳しいことは [Firebase のバナー](https://firebase.google.com/docs/admob/ios/banner)へ

#### インタースティシャルのカスタムイベントを実装する場合

GoogleMobileAds をインポートする.

~~~swift
    import GoogleMobileAds
~~~

GADInterstitial のデリゲートを使う場合, 下記を宣言する.

~~~swift
    class ViewController: UIViewController, GADInterstitialDelegate {
        .
        .
        .
    }    
~~~

GADInterstitial を実装するクラスの中に宣言する

~~~swift
    // StoryBoard や xib ファイルからインスタンス生成
    @IBOutlet weak var showInterstitial: UIButton!
    var customEventInterstitial : GADInterstitial!
~~~

GADInterstitial のインスタンスを生成し, プロパティを定義する. GADInterstitial のインスタンスは一回しか使えないため, GADInterstitial ビューを閉じた場合に GADInterstitial のインスタンスを再度生成すること.

~~~swift
    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view, typically from a nib.
        
        self.customEventInterstitial = loadInterstitialAd()
    }

    // インタースティシャルをロード
    func loadInterstitialAd() -> GADInterstitial {
        let interstitial = GADInterstitial(adUnitID: "ca-app-pub-6044252762240745/3588673112")
        interstitial.delegate = self
        interstitial.load(GADRequest())
        return interstitial
    }
    
    @IBAction func showAd(sender: AnyObject) {
        if self.customEventInterstitial.isReady {
            self.customEventInterstitial.present(fromRootViewController: self)
        }
    }
    
    func interstitialDidDismissScreen(_ ad: GADInterstitial) {
        self.customEventInterstitial = loadInterstitialAd()
    }
~~~

GADInterstitialの詳しいことは [Firebaseのインタースティシャル](https://firebase.google.com/docs/admob/ios/interstitial)へ

![Swift-COMPASS-AdMob](images/09-swift-admob.gif)