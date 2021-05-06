# 設計
[Unityにおける設計パターン](https://speakerdeck.com/torisoup/unityniokerushe-ji-patan)<br>
「Model ← Presenter ← View」矢印の向きを流れにする<br>
<br>
[例えば, Singleton を避ける](http://blog.yuyat.jp/archives/1500)<br>
シングルトンを使用すると、グローバル変数が状態を引き継いでテストしにくくなるという話<br>
毎回作り直す方がテストとしては正しい形<br>
[Dependency Injection vs Singleton Pattern](https://www.reddit.com/r/Unity3D/comments/fvwy3d/dependency_injection_vs_singleton_pattern/)<br>

# Unity Test
[【Unity】Unity Test Runner（Test Framework）入門 - インストールから基本的な使い方・注意点まとめ](https://light11.hatenadiary.com/entry/2020/02/21/212657)<br>

テスト対象をnamespaceで囲ったらテスト側で参照できなくてエラーになった<br>
VS側でエラーを解消してもUnity側が参照してくれない<br>
[Missing reference between 'Assembly-CSharp' and 'Tests' assembly, created with Assembly Definition](https://answers.unity.com/questions/1540387/missing-reference-between-assembly-csharp-and-test.html)<br>
Editorフォルダに入れる必要があるらしい

# Presenterからviewのインタフェースの参照
## インターフェースのGetComponent
方法としては可能<br>
ただ、同じComponentが複数あった場合に区別がつかない（名前などですることは可能だが、変更があった場合に手間が大きくなる）<br>

## インターフェースのSerialize
[【Unity】インターフェイスをSerialize出来るようにするSerializeReferenceのための表示attributeを作ってみた](https://qiita.com/tsukimi_neko/items/7922b2433ed4d8616cce)を入れた<br>
そのまま使用したら```InvalidOperationException: Cannot assign an object deriving from UnityEngine.Object to a managed reference. This is not supported.```のエラーが出た<br>
「UnityEngine.Object」の派生クラスは参照できませんというエラーらしい<br>
ViewがMonobihaviorを継承していたせいだった<br>
とりあえず、今は使用していないのでMonobihaviorの継承を削除して解消した<br>
<br>
以下色々出たが、Monobihaviorを削除したクラスを別のオブジェクトにアタッチしていたのが原因だった<br>
アタッチを削除して解消された<br>
```
You are trying to replace or create a Prefab from the instance 'CalenderPresenter' that contains the script 'TextView', which does not derive from MonoBehaviour. This is not allowed.
Please change the script to derive from MonoBehaviour or remove it from the GameObject.
UnityEngine.GUIUtility:ProcessEvent (int,intptr,bool&)
```
["the script needs to derive from monobehaviour"](https://answers.unity.com/questions/406899/the-script-needs-to-derive-from-monobehaviour.html)
```
'View.TextView' is missing the class attribute 'ExtensionOfNativeClass'!
UnityEngine.GUIUtility:ProcessEvent (int,intptr,bool&)
```
['スクリプト名' is missing the class attribute 'ExtensionOfNativeClass'!　とエラーが出る。](https://teratail.com/questions/322531)

[【Unity】SerializeReferenceをちゃんと理解する](https://light11.hatenadiary.com/entry/2020/07/09/201906)<br>

# カレンダーのマス目作成について
数が42個もあって手動のアタッチは面倒なのでinstantiateしたい<br>
instantiateにはMonobihaviorを継承している必要があるのでinterfaceだけを参照する状態ではできない<br>
~1. ButtonのViewにMonobihaviorを継承したものを作成する~<br>
~2. 1のクラスを参照するクラスを作成する（SerializeFieldしたいのでMonobihaviorを継承している必要がある）~<br>
どのように考えても、インターフェースから参照する道が見えない。<br>
オブジェクトの作成はクラスを使用し、作成したオブジェクトはインタフェースを参照する方法にする。




