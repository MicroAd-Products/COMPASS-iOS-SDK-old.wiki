# COMPASS SDK for iOS 

## 開発環境

 * 対象 OS  
iOS 8.0 以上

 * 最新の Xcode を使用

 * 利用フレームワーク
   * UIKit.framework
   * CoreLocation.framework
   * AdSupport.framework
   * GoogleMobileAds.Framework (AdMob Mediation を利用する場合)
 
 * サードパーティーライブラリ管理
 	* CocoaPods (GoogleMobileAds を導入するため)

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

![import COMPASSDK](images/import_build_config.gif)

### SDK を使用するための設定

 1. Info.plist に追加するプロパティは以下を参照.　　
 
| キー                                | 型      | 値                                                                              　   |
|:-----------------------------------|:--------|:-------------------------------------------------------------------------------------|
| CompassSDKInlineSpotID             | String  | 管理画面にて発行されたインライン広告枠コード <br>インライン広告を使用する場合に設定                                               |
| CompassSDKInterstitialSpotID       | String  | 管理画面にて発行されたインターステシャル広告枠コード <br>インターステシャル広告を使用する場合に設定 | 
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

#### インライン広告設定手順

CompassView を実装するクラスのヘッダファイルに CompassView をインポートする.

~~~objectivec
	#import "CompassView.h"
~~~

CompassView のデリゲートメソッドを実装する場合, ヘッダファイルにあるインターフェースで宣言する.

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
    // デリゲートメソッドを使う時, デリゲートをアサインする.
    [self.compassView setDelegate:self];
    // ビューの番号を設定する
    [self.compassView setTag:1];
    // 位置情報サービスへのリクエスト
    [self.compassView requestLocation:YES]; 
    // 広告をロードする
    [self.compassView load];
~~~

##### インライン広告クラス詳細
 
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
 
 * デリゲートメソッド (任意)
 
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
   	
#### インターステシャル広告設定手順

CompassInterstitialView を実装するクラスのヘッダファイルに CompassInterstitialView をインポートする.

~~~objectivec
	#import "CompassInterstitialView.h"
~~~

CompassInterstitialView のデリゲートメソッドを実装する場合, ヘッダファイルにあるインターフェースで宣言する.

~~~objectivec
	@interface ViewController : UIViewController <CompassInterstitialViewDelegate>
~~~

CompassInterstitialView を実装するクラスのインターフェースの中に CompassInterstitialView を宣言する.

~~~objectivec
    @property (nonatomic,retain) CompassInterstitialView *compassInterstitialView;
~~~

CompassInterstitialView を実装するインプレメンテーションクラスの中に CompassInterstitialView のインスタンスを生成して必要なプロパティを定義する.

~~~objectivec
    self.compassInterstitialView = [CompassInterstitialView sharedManager];
    // デリゲートメソッドを使う時, デリゲートをアサインする.
    [self.compassInterstitialView setDelegate:self];
    // ビューの番号を定義する
    [self.compassInterstitialView setTag:2];
    // 位置情報サービスへのリクエスト
    [self.compassInterstitialView requestLocation:YES];
    // 広告をロードと表示する
    [self.compassInterstitialView showAd];
~~~

	
##### インターステシャル広告クラス詳細
 
 * メソッド一覧
 
 | メソッド名         |引数             | 引数概要                                          | 戻り値                   |概要                                                                     |
 |:-----------------|:----------------|:------------------------------------------------|:------------------------|:------------------------------------------------------------------------|
 | sharedManager    |-                |-                                                |CompassInterstitialView  |CompassInterstitialView を<br>返すメソッド (シングルトン)                      | 
 | setTag           |(NSInteger)tag   | 設定するタグ                                      |void                     |タグの設定                                                                | 
 | showAd           |-                |-                                                |void                     |インタースティシャル広告の表示<br>Info.plist に設定している広告を表示する           |
 | showAd           |(NSString *)spotID |表示したい広告の spotID                             |void                     |インタースティシャル広告の表示<br>引数で指定した広告を表示させる                   |
 | requestLocation  |(BOOL)shouldRequestLocationRepeatedly   |常に位置情報を取得するか<br>YES :行う<br> NO:行わない  |void                     |位置情報の許可ダイアログを表示<br> 広告でのみ位置情報を取得させる場合に呼び出しが必要 |
 
 * デリゲートメソッド (任意)
 
 | メソッド名              |引数                                | 引数概要              |概要                                       |
 |:----------------------|:----------------------------------|:---------------------|:-----------------------------------------|
 | isLoadCompassSuccess  |(NSInteger)tag                     |ビューのタグ            |広告のロード成功                             | 
 | isLoadCompassFailure  |(NSInteger)tag<br>(NSError *)error|ビューのタグ<br>エラー情報|広告のロード失敗 <br> エラーの内訳は下表を参照|
 | isShowCompass         |(NSInteger)tag                     |ビューのタグ            |広告の表示完了                              |
 | isDismissCompass      |(NSInteger)tag                     |ビューのタグ            |広告の非表示完了                             |
 
 * エラー情報概要
  
 | NSError 変数名・キー名          |概要                                       |
 |:------------------------------|:-----------------------------------------|
 |Domain                         |エラードメイン<br>CVErrorDomain で固定        |
 |Code                           |エラーコード <br> 各概要については下表を参照 |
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
 |CIVErrorCodeFailureShow       |インタースティシャル広告表示失敗によるエラー    |

![ObjC-COMPASS](images/banner_interstitial.gif)

#### AdMob Mediation を使う場合
事前

* COMPASS SDK をインポート
* COMPASS SDK ビルド設定
* Info.plist に COMPASS SDK の設定を追加
* CocoaPods で GoogleMobileAds SDK をインストールする
* AdMob 管理画面でアプリを登録

##### GoogleMobileAds SDKをインストールする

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

![install CocoaPods](images/install_cocoapods.gif)

**AdMob Mediation を使う場合 .xcodeproj ではなく CocoaPods で生成された .xcworkspace を使う.**

##### AdMob 管理画面場でカスタムイベントを作成

![add Custom Event](images/customevent.png)

 
| 項目                   |値                                  |
|:----------------------|:-----------------------------------|
|Class Name             |CompassCustomEventBanner (バナー) <br> CompassCustomEventInterstitial (インタースティシャル)  |
|Label                  |AdMob のリポートに使うラベル (変更不可能)　　 |
|Parameter              |COMPASS 管理画面で発行された広告枠 ID      |


##### バナーのカスタムイベントを実装する場合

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

##### インタースティシャルのカスタムイベントを実装する場合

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

![ObjC-COMPASS-AdMob](images/admob.gif)

GADInterstitial の詳しいことは [Firebase のインタースティシャル](https://firebase.google.com/docs/admob/ios/interstitial)へ


### Swift で開発する場合
COMPASS SDK とライブラリのインポートしビルド設定を行った後に, "Bridging header" ファイルを作成する. ("Bridging Header" ファイルが .xcodeproj または .xcworkspace の同じディレクトリに配置する.)

"Bridging header" ファイルに以下のコードを追加する

~~~swift
	// CompassView API を使う場合
	#import "CompassView.h"
	// CompassInterstitialView API を使う場合
	#import "CompassInterstitialView.h"
~~~

#### インライン広告設定手順

CompassView のデリゲートメソッドを実装する場合, 宣言する.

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
    self.inline = CompassView.init(uiView: inlineView)
    // デリゲートメソッドを使う時, デリゲートをアサインする.
    self.inline?.delegate = self
    // 広告をロードする
    self.inline!.load()
~~~

#### インタースティシャル広告設定手順

CompassInterstitialView のデリゲートメソッドを実装する場合, 宣言する.

~~~swift
	class ViewController: UIViewController, CompassInterstitialViewDelegate
~~~

CompassInterstitialView を実装するクラスの中に CompassInterstitialView を宣言する.

~~~swift
    var compassInterstitial : CompassInterstitialView!
~~~

CompassInterstitialView を実装するメソッドの中に CompassInterstitialView のインスタンスを生成して必要なプロパティを定義する.

~~~swift
    self.compassInterstitial = CompassInterstitialView.sharedManager()
    self.compassInterstitial.delegate = self
    self.compassInterstitial.showAd()
~~~

![Swift-COMPASS](images/swift-compass.gif)
 
#### AdMob Mediation を使う場合
事前

* COMPASS SDK をインポート
* COMPASS SDK ビルド設定
* Info.plist に COMPASS SDK の設定を追加
* CocoaPods で GoogleMobileAds SDK をインストールする
* AdMob 管理画面でアプリを登録

##### GoogleMobileAds SDK をインストールする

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

![install CocoaPods](images/install_cocoapods.gif)

**AdMob Mediation を使う場合 .xcodeproj ではなく CocoaPods で生成された .xcworkspace を使う.**

#### AdMob 管理画面場でカスタムイベントを作成

![Add Custom Event](images/customevent.png)

 
| 項目                   |値                                  |
|:----------------------|:-----------------------------------|
|Class Name             |CompassCustomEventBanner (バナー) <br> CompassCustomEventInterstitial (インタースティシャル)  |
|Label                  |AdMob のリポートに使うラベル(変更不可能)　　|
|Parameter              |COMPASS 管理画面で発行された広告枠 ID     |


##### バナーのカスタムイベントを実装する場合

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

##### インタースティシャルのカスタムイベントを実装する場合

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


![Swift-COMPASS-AdMob](images/swift-admob.gif)