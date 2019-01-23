## システム的な仕様
#### ターン処理
GameManagerのUpDataで遷移状態を指定して動かしています。  

| 状態 | 状態の解説 |
|:---:|:---|
| Input | 入力状態、プレイヤーの行動を受け付けます |
| Enemy | 敵の行動中 |



#### 攻撃処理
`Attack.AttackExec`を呼び出して使います。  
`AttackSource`にはダメージとデバフ等の情報を保有しています。   
  
例：  
`Attack attack = GetComponent<Attack>(); `  
`AttackSource as = new AttackSource();`  
`StatusData A = new StatusData()`  
`StatusData B = new StatusData()`  

`as.SetDamage(A.atk * 4 - B.Def * 2);`  
`as.Addbuff("POISON");`  

`attack.AttackExec(as); //攻撃を実行`  

#### 移動処理  
１ターンに一度動ける、現在は実装していないがコスト制にして2回行動出来るようにしたい。  
壁も検知する。現状ではspritにcolliderが入っていれば壁として認識するはず…

### ToDoリスト  
攻撃のシステムを作る。
将来的にはスキルにも応用できるように汎用性を持たせる。  

----
### 最終目的  
> プレイヤーの移動と通常攻撃  
> 敵の移動と攻撃の選択  
> 攻撃の汎用化→スキルなどにも応用できるようにする。  




