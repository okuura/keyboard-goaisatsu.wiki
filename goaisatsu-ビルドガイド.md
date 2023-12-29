自作キーボードキットgoaisatsuのビルドガイドです。

goaisatsuは以下の特徴を有するキーボードです。
* 左右分割型JIS配列キーボード
* エンターキーを打鍵しやすいよう右側キーボードのキー配列を斜めに配置
* ファンクションキー、カーソルキーを配置
* 左右をぴったり合わせても使える構成
* 左側に数字の6キーを配置

<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/2dfa889f-af4a-42bc-b5f4-a30958d9bf4b" width="800px">

販売：  
キーボードカタログ（Remap）：https://remap-keys.app/catalog/hYVYtZypfiunSIhrOYjS
  
組み立てる際はこのビルドガイドを読んでいただき、内容物の確認や作業工程を把握された上で作業を実施してください。

# 準備
## キット同梱品
組み立てる前に以下の部品がキットに含まれるかをご確認ください。

| 部品 | 数量 | 写真 |
----|---- |----  
| PCB | 左右1セット | <img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/669401bb-f38c-423d-aa40-92f1eb1d6a5d" width="400px"> |  |
| フロントプレート | 左右1セット | <img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/cb6b7b1b-dfd7-4b6b-8734-097b683520f6" width="400px"> |
| バックプレート | 左右1セット | <img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/e62e4f3d-5574-47f0-ad92-acdfd646ad06" width="400px"> |
| バックプレートカバー | 左右1セット | <img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/5c0d5efd-3b4c-4290-82c8-a49fd381eb92" width="400px"> |
| ProMicro(USB-Micro-B) ※袋に同梱されているピンは不要（代わりにコンスルーを利用） | 2 | <img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/5382dfbd-db75-4e6d-8319-d044f2dbf854" width="400px"> |
| コンスルー | 4 | <img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/ec9deb21-d4e2-4e82-9dcd-0ed0bae51ab6" width="400px"> |
| TRRSソケット | 2 | <img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/32b66a2a-a418-481f-928d-a4686cb70e20" width="400px"> | 
| リセットスイッチ | 2 | <img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/c99410de-fd0d-4774-8225-1df45be5ecf6" width="400px"> |
| スイッチソケット(Hot-swap) | 82 | <img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/dfe03a7f-bf79-453f-90b0-8e5573b028cb" width="400px"> | 
| リードタイプダイオード | 82 | <img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/51bfd57d-f333-4d06-a76a-98f4f2d3fe76" width="400px"> |
| 2Uスタビライザー | 2 | <img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/44a68266-7740-4ac8-91e7-ef42cdd3184e" width="400px"> |
| M2ネジ | 30 | <img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/6b696091-20eb-4043-a979-e7a30e2f62fe" width="400px"> |
| M2スペーサー(4mm,ｵｽﾒｽ) | 6 | <img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/b34eaf3f-4400-4c03-a367-1178204440fd" width="400px"> |
| M2スペーサー(4mm,ﾒｽﾒｽ) | 6 | <img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/92c7ff9c-df85-477d-ad4d-42e87b395c72" width="400px"> |
| M2スペーサー(7mm,ﾒｽﾒｽ) | 12 | <img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/66b6645a-e673-4ca0-a298-cdbe01eb4c4c" width="400px"> | 
| ゴム足 | 8 | <img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/341abe1b-c6e9-40bf-bdcf-0008fbb193d5" width="400px"> | 
| ヤスリ | 1（必要なキットに同梱。[pcbプレートの組み立て](https://github.com/okuura/keyboard-goaisatsu/wiki/goaisatsu-ビルドガイド#pcbプレートの組み立て)にて解説。） | <img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/88e06617-32dc-44bf-915c-fc02deb36d08" width="400px"> | 


## 別途用意が必要な部品
キットを組み立てる上で以下の部品が必要になりますが、キットには同梱されていません。  
ご自身でご用意の上組み立てを進めてください。

| 部品 | 数量 | 
----|---- 
| MX互換キースイッチ | 82 | 
| JIS配列キーキャップ | 82 | 
| TRRSケーブル | 1 | 
| USB-A to USB-Micro-Bケーブル | 1 | 

## 組み立てに必要な工具
キットの組み立てには以下の工具が必要です。  
ご自身でご用意の上組み立てを進めてください。
* はんだ
* はんだごて
* ニッパー
* ドライバー
* ピンセット
* サインペン（必須ではない）

# 組み立て手順
## ファームウェアの書き込み
はじめにProMicroにキーボードのファームウェアを書き込みます。ファームウェアはブラウザ経由で書き込むことが可能です。  
Google Chromeブラウザから https://remap-keys.app/catalog/hYVYtZypfiunSIhrOYjS/firmware にアクセスします。  
下記赤丸部の「FLASH」をクリックします（Google Chrome以外のブラウザでは「FLASH」が表示されません）。

<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/1097e3e5-1d69-45e8-acc3-dc94d8902503" width="800px">

ダイアログが表示されますが、そのまま「FLASH」クリックします。

<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/d32287e3-8538-47f6-baa8-2a679e819b01" width="800px">

以下の状態になります。このタイミングで作業PCとProMicroを接続します。

<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/53e2df00-c488-40c4-890e-aec2f96cfb81" width="800px">
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/a19378a8-d8c3-4eb9-a698-d634517deaca" width="800px">

すると、デバイスを認識して表示が変わりますが、ここでは何も接続せずそのままProMicroをリセットします。  
リセットはProMicroのGNDとRSTをピンセットでショートすることで行えます。  

<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/b6972dbb-a5c1-422d-8cec-13f4ee32e3e5" width="800px">

リセットすると、デバイス一覧が更新されるので表示されたデバイスを素早くクリックし「接続」もクリックします。

<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/cff6277d-9589-4c59-954c-cde128c4d13b" width="800px">

ファームウェアがProMicroに書き込まれ、「Writing the firmware finished successfully.」が表示されたらファームウェア書き込み成功です。

<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/d0b6a074-d146-4dbb-91cf-ea005dfdf132" width="800px">

上記ファームウェアの書き込みをProMicro２個分実施してください。
  
【参考】  
一度ファームウェアを書き込むと、FLASH時にデバイス一覧にProMicroが表示されなくなる場合があります。  
その際もProMicroをリセットするとデバイス一覧に表示され、ファームウェアを書き込むことができるようになります。
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/c13d518d-d7ff-4e6f-b7ce-54007cc9759b" width="400px">

## キーボード本体の組み立て
### ダイオードとスイッチソケットのはんだ付け
まず、キット同梱のPCBにダイオードとスイッチソケットをはんだ付けします。  
ダイオードとスイッチソケットは以下の写真のようにダイオードの記号やスイッチソケットの形状が印字されている面に配置・はんだ付けします。  
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/36e5f848-f425-451f-8e67-1aa670be30b1" width="800px">

ダイオードは以下のようにダイオード本体に印字されている黒線とPCBに印字されているダイオード記号の棒線の向きが合うようにPCBに差し込みはんだ付けします。  
PCBの裏面にダイオードのリードがはみ出しますが、ニッパーで切り取ります。  
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/b269f621-e739-43a1-b135-ea24eff781b0" width="800px">

スイッチソケットは凹凸がPCBにはめ込めるようになっているので、PCBにはめ込んではんだ付けします。（動作確認時にスイッチソケットがはんだ付けできていないケースがよくあるため、しっかりスイッチソケットとPCBがはんだ付けできているか確認ください）  

<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/0f872ec5-467c-4627-82bc-0bdf8882b3c1" width="800px">

以下のようにダイオード×82、スイッチソケット×82をはんだ付けできれば完了です。  
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/37b88fca-4270-4dfb-9791-99984ecd04de" width="800px">

### TRRSソケットとリセットスイッチのはんだ付け
次にTRRSソケットとリセットスイッチをはんだ付けします。  
TRRSソケットはPCBの印字に従って差し込み、PCBの裏側からはんだ付けします。左右で計2箇所はんだ付けできれば完了です。  
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/8ea8e22d-3216-4752-9082-a9d78e741c90" width="800px">

<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/09ada808-9c04-495a-9fac-d7b168e81b2c" width="800px">
  
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/09be5494-4bb8-4777-a006-0cd73fd4944a" width="800px">

リセットスイッチもPCBの印字に従って差し込み、PCBの裏側からはんだ付けします。こちらも左右で計2箇所はんだ付けできれば完了です。
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/f2686375-27a5-4f67-b145-8ee0552bda77" width="800px">

<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/b09dcbe3-0a11-4c08-b820-264915531160" width="800px">

### ProMicroのはんだ付け
ProMicroのはんだ付けは少しコツが必要です。  
ProMicroはPCBに抜き差しできるよう、コンスルーをはんだ付けします。なお、コンスルーには向きがあるため注意します。  
コンスルー側面からピンが見える向きを表、ピンが見えない向きを裏とします。  
そして、表でピンがある側を上、ピンがない側を下とします。  
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/271cb60b-2c0c-476b-8a8d-2ba52de5a498" width="800px">

ProMicroを側面から見た際、両方のコンスルーの表が見え、かつProMicroの基盤側に上がくるようにコンスルーを差し込みます。  
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/ae6f331f-1790-420f-8bee-4e08afcbb76d" width="800px">

反対から見ると、コンスルーが両方とも裏になります。
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/cc8311c9-f0ec-4546-a7b3-61fb584c4d5c" width="800px">

ProMicroにコンスルーを差し込んだらProMicroとコンスルーをはんだ付けしますが、一度PCBにProMicroとコンスルーを差し込んでからはんだ付けすると安定してはんだ付けできます。
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/47cc385b-2b5b-406a-9541-1733aa2b3ef0" width="800px">

ProMicroとコンスルーを2個分はんだ付けしたら完了です。

### PCB・プレートの組み立て
はんだ付けが完了したら、PCBとプレートを組み立てます。  
ちなみに、プレートの側面は未塗装のため、サインペンで側面を塗ると質感が向上するのでおすすめです。
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/fdfe3fb0-23f9-46aa-a6ba-a8ba696bdb49" width="800px">


まずバックプレートを用意します。  
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/9513a936-b97d-4444-ae64-db20b78cf726" width="800px">

PCBではんだ付けした面を下側にし、バックプレートに重ねます。PCBにはスペーサー用の穴を空けているため、M2スペーサー(7mm,ﾒｽﾒｽ)を差し込みます。  
この際、左PCBのシフトキーと右PCBのエンターキーに2Uスタビライザーをはめ込みます。  
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/cf55a49b-b0c1-43e4-b13f-cedaada0ae0b" width="800px">

<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/2d91b3f2-0d1d-4aa8-bec5-6b832c12b8fe" width="800px">
  
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/b78ba616-8d93-4409-858a-6839b78f5018" width="800px">


そのままではバックプレートにM2スペーサー(7mm,ﾒｽﾒｽ)がねじ止めされていないため、バックプレートの裏からねじ止めします。  
赤丸箇所はM2スペーサー(4mm,ｵｽﾒｽ)でねじ止めし、その他はM2ネジでねじ止めします。  
この際、バックプレートの裏面からProMicroも差し込んでください。  
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/705dfe73-cbe7-4a23-ac72-31223e30755b" width="800px">

<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/7351e3c3-6ad4-4dea-817b-7f151bc1db4c" width="800px">

次に、バックプレートカバーにねじ止めします。  
バックプレートの向きに注意し、以下のように赤丸箇所にM2スペーサー(4mm,ﾒｽﾒｽ) を配置し、裏側からM2ネジでねじ止めします。  
青丸箇所はこのタイミングではねじ止めしません。  
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/0865439f-39c5-480a-a88b-aa549ad75e0b" width="800px">

<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/f538c3b7-d60d-46ac-9a69-208068096767" width="800px">

バックプレートカバーをバックプレートに重ねて青丸箇所をM2ネジでねじ止めします。
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/c5d06968-011b-4643-b5e4-432ca93e12dc" width="800px">

<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/4fb97c3f-84c5-4eaf-8937-7bf7f4bb21cd" width="800px">

最後にPCBにフロントプレートを重ね、M2ネジでねじ止めします。
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/695fdff2-1840-4f1b-9445-8ef2316231e1" width="800px">

<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/c1c1dbc1-75c6-4649-a51c-20ff8a143a69" width="800px">

> [!WARNING]
> 一部のキースイッチでフロントプレートへのはめ込みが難しい（かなり力を入れないとはめ込めない）という報告があります。その際は同梱のやすりでフロントプレートを削っていただけますとはめ込みやすくなります。ご迷惑をおかけして申し訳ございません。

バックプレートとバックプレートカバーにゴム足を貼り付けます。  

フロントプレートの上から好みのキースイッチとキーキャップをはめ込めば完成です。  
TRRSケーブルを左右のTRRSジャックに差し込み、USBケーブルでPCと接続すればキーボードとして使用できます。  
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/a151a33f-eca3-4f37-82dd-31d9781ed81b" width="800px">

<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/557c2bee-570d-4f49-aaed-04ddb677e8fe" width="800px">

## キーマップの変更
goisatsuはRemapによるキーマップ変更に対応しています。  
Google Chromeブラウザで https://remap-keys.app/ にアクセスし、「START REMAP FOR YOUR KEYBOARD」をクリックします。  
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/0174f111-823a-4219-a7cc-c07fc9b929e8" width="800px">

画面が遷移するので、「＋KEYBOARD」をクリックします。
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/2ec8d2cd-4097-44a7-8be5-d3b450d48822" width="800px">

デバイス一覧に「goaisatsu」が表示されるのでクリックし、接続をクリックします。
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/027528b3-051c-4e21-a1dc-4cd95684d67c" width="800px">

キーボードのレイアウトが表示されるので、好みのキーマップに変更します。  
キーマップの変更には以下の記事が参考になります。
https://salicylic-acid3.hatenablog.com/entry/remap-manual  
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/42a081ed-360d-4321-8213-69d4a19549c7" width="800px">

参考までに作者は普段以下のキーマップで作業しています。  
https://remap-keys.app/catalog/hYVYtZypfiunSIhrOYjS/keymap?id=jst223cz2xY7gLuIIEu1  
・シフトキーの左右短押しで英字/かなを切り替え（Mac配列ライク）  
・シフトキーの左を押しながらNキーでbackspace、Mキーでdelete    
・シフトキーの左を押しながらHJKLでカーソルキー操作（viライク）  
<img src="https://github.com/okuura/keyboard-goaisatsu/assets/1710567/98a4fd75-f6f0-4131-9184-fe4ab9167765" width="800px">

以上