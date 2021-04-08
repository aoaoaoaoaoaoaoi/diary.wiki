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


