# 開発環境構築

## OS
Windows, MacOS, Linuxで開発、動作可能です。  
3D LED実機との通信、3D LEDのシミュレータはLedLibに含まれており、コンテンツ開発はLedLibの機能を使いながら行います。

## ライブラリ

開発OS、LedLib、コンテンツによって必要なライブラリは異なります。  
最初はLedLibには手を入れず、コンテンツのみを開発することを推奨します。

### Windows

コンテンツを作るだけならば、ライブラリのインストールは不要です。

||OpenCV|Boost|
|:----|:----:|:----:|
|LedLib|○|○|
|Content|-|-|

OpenCVはビルドイメージが付属されていますが、Boostは自力でビルドする必要があります。

### MacOS

||OpenCV|Boost|
|:----|:----:|:----:|
|LedLib|○|○|
|Content|○|-|

$ brew install opencv boost

### Linux

||OpenCV|Boost|
|:----|:----:|:----:|
|LedLib|○|○|
|Content|?|?|

## プログラミング言語

### LebLib

C++のみ

開発IDE

|OS|IDE|
|:--|:--|
|Windows|Visual Studio※|
|MacOS|XCode|
|Linux|?|

※フリー版（Visual Studio Communityなど）で開発可能と思うが未検証

### コンテンツ

||Windows|MacOS|Linux|
|:--|:--:|:--:|:--:|
|C++|○|○|○|
|Ruby|○※1|○|未対応※2|
|Python2※3|○|○|未対応※2|
|Python3|○|○|未対応※2|

※1 Ruby2.4だと動作しない。2.3などにしてください。  
※2 LedLibを.soにビルドするmakefileを作れば対応可能と考えています。  
※3 2.7以上にすること。