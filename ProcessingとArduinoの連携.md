本ページは、Processingを使ってArduinoと連携した簡単なアプリを作るためのチュートリアルです。

## Processingとは
Processingとは、電子アートやビジュアルデザインのためのプログラミング言語とその総合開発環境を指しており、以下のような特徴があります。

* 非エンジニアに向けられて作られた言語なので導入が簡単
* 画面やボタンがあるアプリケーションを簡単に作ることが出来る
* Arduinoとの連携が容易（やっている人がたくさんいるのでWebの情報も豊富！）

Processingを応用すると [2015.eeic.jp](http://2015.eeic.jp/exhibition.html) のようにWebの背景にアニメーションを埋め込むことも簡単にできます。

## Processing IDE（開発環境）のダウンロード
Processingを利用するためには、そのための開発環境をPCにインストールする必要があります。
以下のリンクアクセスから自分のOS（Windows, Mac）に合わせたインストーラをダウンロードして実行しましょう。（寄付をするか聞かれますが、どちらでも問題ないです。）
> https://processing.org/download/

にアクセスして、

> Download →　No Donationを選択してDownloadをクリック　→　あなたのOSを選択

で無料で入手できます。（寄付はしたければどうぞ。しなくても特に問題ありません。）

このファイルを解凍して中にある **processing.exe** をクリックすると **processing** が起動します。

## Processing入門
ここからはProcessingを使って簡単な描画をしてみます。まず下のコードをProcessing IDEにコピーしてみましょう。
```processing
void setup(){

    //ウィンドウのサイズ (横, 縦)[単位はpx]
    size(400, 400);

    //背景の色 (R:赤,G:緑,B:青)[0~255の範囲]
    background(255,255,255);
}

void draw(){

    //直後の図形を塗りつぶすの色 (R:赤,G:緑,B:青)[0~255の範囲]
    fill(0,0,255);

    //円の描画 (中心のx座標, 中心のy座標, x方向の半径, y方向の半径)[単位はpx]
    ellipse(200, 200, 300, 300);
}
```
draw()というのはArduinoのloop()と同じです。
RGBがわからない場合はググってください。  
左上の再生ボタンをクリック（実行）すると青い円があるウィンドウが表示されます。
次はウィンドウを消してみたあと、プログラムの数字をいろいろ変えてみてもう一度実行してみましょう。
座標を指定することで簡単に図形描画ができることがわかると思います。
もっといろいろやってみたい人はググって下さい。
> https://liginc.co.jp/186614

## ProcessingとArduinoの連携（シリアル通信）
Processing と Arduino はシリアル通信という方法で通信することが出来ます。本章は Processing から Arduino にデータを送る場合と Arduino から Processing にデータを送る場合のチュートリアルです。  
発展的な内容ですが、二つ以上のデータを送りたい場合とかは[ここ](http://qiita.com/JotaroS/items/65d19e0e54a88c9d2be9)を参考しても面白いかもしれません。  
### シリアル通信
ArduinoとPC間の通信でよく使われる通信方式です。詳しくは以下とかにありますが、使う分には全く知らなくて大丈夫です。（筆者も正直知りません）

> [シリアル通信（Wikipedia）](https://ja.wikipedia.org/wiki/%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E9%80%9A%E4%BF%A1)

### Arduino から Processing にセンサの情報を送信
手をかざしたら画面の中の円の大きさが変わるアプリを作ります  
<img width="400" src="https://cloud.githubusercontent.com/assets/22557038/19158827/2b830da0-8c25-11e6-9231-64055a4e4922.png">  
手順
* Groveの照度センサをGroveシールドのA1端子に差し込み、Arduino IDEから以下のプログラムをArduinoに書き込む。
```arduino
//この変数にセンサの値が格納されます．
//今回は1 byteずつデータを送信するので(unsigned char)という1 byte(0~255の間の数値を格納できる)の型にしました。
unsigned char sensorvalue = 0;

void setup() {

  //シリアル通信の通信速度の指定。Processing側と合わせる必要があります
  Serial.begin(9600);

}

void loop() {

  //analogReadは(0~1023)の間の数値を返すので、sensorvalueの型に合わせるために4で割る
  sensorvalue = analogRead(A0)/4;

  //シリアル通信でsensorvalueの値を送る。
  Serial.write(sensorvalue);

  //値を送りすぎると上手く行かないので遅らせる。
  delay(100);

}
```
* Arduino IDEの「ツール」タブを開き、「ポート：xxxx(Arduino/Genuino Pro)」となっている部分のxxxxを確認する。
* 以下のプログラムをProcessingに書き込み、実行する（プログラム中のxxxxには手順2で確認したものを入れる）
```processing
// とりあえず入れることでシリアル通信周りの関数を使えるようになります。
import processing.serial.*;

// シリアル通信のポートに名前を付けます
Serial myPort;

// Arduinoから送られる値を入れるための変数。今回は円の半径として使うのでradiusと名付けました
int radius;

void setup() {
  size(400, 400);
  background(255);

  //シリアル通信を開始します。最後の値はArduinoに書き込んだものと合わせましょう
  //（プログラム中のxxxxには手順2で確認したものを入れる）
  myPort = new Serial(this, "xxxx", 9600);

}

void draw() {
  noStroke();

  //Arduinoから送られてきた値を変数radiusに格納します。何も送られてきていないときは-1が入ります
  radius = myPort.read();

  //何も送られていない場合に中身を実行しないようにif文を書きます
  if (radius != -1) {

    //画面を更新するために一度画面を真っ白に戻します
    background(255);

    //Arduinoから得られた値をもとに円を描き直します
    fill(0,0,255);
    ellipse(200, 200, radius*1.5, radius*1.5);

  }
}
```

### Processing から Arduino にセンサの情報を送信
画面をクリックしたらLEDが光るプログラムを作ります  

手順
* GroveのLEDモジュールををGroveシールドのD4端子に差し込み、Arduino IDEから以下のプログラムをArduinoに書き込む。
```arduino
void setup() {

  //シリアル通信の通信速度の指定。Processing側と合わせる必要があります
  Serial.begin(9600);

  //LEDを入れたピンを出力モードに指定します
  pinMode(4, OUTPUT);
}

void loop() {

  // シリアル通信でデータが送られてくるまで待つ。
  if (Serial.available() > 0) {

    // 一文字分データを取り出す。
    char c = Serial.read();

    // nが送られてきたらLEDを点灯させる。
    if (c == 'n') {
      digitalWrite(4, HIGH);
    }

    // fが送られてきたらLEDを消灯させる。
    else if (c == 'f') {
      digitalWrite(4, LOW);
    }
  }
}
```

* Arduino IDEの「ツール」タブを開き、「ポート：xxxx(Arduino/Genuino Pro)」となっている部分のxxxxを確認する。
* 以下のプログラムをProcessingに書き込み、実行する（プログラム中のxxxxには手順2で確認したものを入れる）
```processing

// とりあえず入れることでシリアル通信周りの関数を使えるようになります。
import processing.serial.*;

// シリアル通信のポートに名前を付けます
Serial myPort;

// LEDの状態を保存する変数を定義します
char flag = 'f';


void setup() {
  size(400, 400);
  background(255);
  myPort = new Serial(this, "COM4", 9600);
}

void draw() {
  if (flag == 'n') {
    background(255);
  } else {
    background(0);
  }
}

void mousePressed() {
  if (flag == 'n') {
    flag = 'f';
    myPort.write(flag);
  } else {
    flag = 'n';
    myPort.write(flag);
  }
}
```

