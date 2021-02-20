# Name Define
フォルダ名:snake_case    
object,tag,scoreholder,CustomNBT,team:PascalCase,UPPERCASE(四文字以下)    
score_holderは先頭に`$`をつける    
# Status Calculation Define
ステータスに対する全ての計算式は原則として    
`X = ($BASE + $ADD) * $AddMul * $MUL`
で行うこと。

$Base:原則として弄らない     
$ADD:原則として、加減処理のみを入れる    
$AddMul:原則として、和の積の処理のみを入れる   
$MUL:原則として、乗除同士の処理のみを入れる    

Status List    
|object|description|
|:--:|:--:|
|MaxHP|最大HP|

軽量化メモ
対象を複数取るfunctionを実行する際は、なるべくasを使わず、if entityのみで判別する。