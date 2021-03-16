# Pulse Data Adjuster について
　Pulse Data Adjuster (PDA)は、任意のサンプル数を持つデータ対するフィルタイリング・整列・その他加工を行えるクラスオブジェクトライブラリです。
このwikiでは、簡単なサンプルを用いたライブラリの使い方をまとめています。
![システムの概略図](wiki/img_for_wiki/1.png)
私は触覚センサから得たサンプルをLabStreamingLayer(LSL)という収録システムに通し、システムが出力するxdfファイルを扱います。xdfファイルには、収録したサンプルはもちろん、サンプル一つ一つに対して与えられたタイムスタンプ、収録の状況を示したヘッダーなど、さまざまな情報が格納されています。当リポジトリの「exp ○○」ファイルの中にあるuntitledsはすべてこのxdfファイルです

　当wikiでは、リポジトリ内のコードとxdfファイルを参考にしつつ使用方法を説明するものとなっています。LabStreamingLayerの使用方法・触覚センサの使用方法については割愛させていただきますため、当wikiのターゲットは、「何らかのデバイスをLabStreamingLayerで収録して、xdfファイルをゲットした！さて、解析しよう！」という方に向けてです。

加えて、このコードたちはpythonを用いてコーディングされており、python初級者～中級者レベルの


# PDAの使い方
## xdf readerについて
　xdr_reader.pyは、xdfファイルをPDAで扱えるデータ形式にパースするクラスオブジェクトです。参考コード:_part_test.pyを参考に使い方を追います。

### クラスオブジェクトxdfReaderの呼び出し

![xdf_readerの呼び出し](wiki/img_for_wiki/2.png)
　まず、xdf_readerとPulseDataAdjusterをimportしてください。xdfReaderクラスは、`exp = xr.xdfReader(file_path='',show=Boolean)`
で呼び出します。変数`exp`に呼び出したクラスオブジェクトが格納されています。この時点で`exp`には、xdfファイルの全データがpython用に変形されて保存されます。

### データの内容確認
pythonではクラスオブジェクトに対して`exp.○○`とすることで、クラス内関数を呼びだせます。
`exp.findStreamName()`と`exp.samplingRateVerify()`もまたxdf readerの持つ関数です。

前者は、xdfファイルに格納されたデータの中にあるストリームの名前を表示します。この参考データは、触覚センサ(BoiSigPressure)と心電図計(Apstest)を同時に計測してxdfファイルに収録したので、この2つが表示されます。表示結果には、ストリーム名、サンプリング周波数(Fs)、チャンネル数(Ch)が表示されます。
![findStreamNameの出力](wiki/img_for_wiki/3.png)

後者は、xdfファイルの収録が正当であったか調べるための関数で、サンプリングレートをもとに正当性を評価します。ネットワークの環境によっては、LSL収録したサンプルの間隔は遅延により崩れるものですので、保存したサンプルが正当か毎回確認してください。
![sampleRateVerifyの出力](wiki/img_for_wiki/4.png)
