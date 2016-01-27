# 短期的
* arrayからArrayListに
* singletonの遅延初期化はもういらない

# 長期的なリファクタリング
* 不完全なコンストラクタやsetterで矛盾したモデルが作成できることを改善
* setter・getterの削除
* 全てimmutable object
* TestSuite が刺さる。Spock内で動かす。
