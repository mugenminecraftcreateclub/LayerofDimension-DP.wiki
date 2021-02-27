# Name Define
フォルダ,ファイル名,storage_name:snake_case    
object,tag,scoreholder,CustomNBT,team,storage_path:PascalCase,UPPERCASE(四文字以下)    
score_holderは先頭に`$`をつける    
# Status Calculation Define
ステータスに対する全ての計算式は原則として    
`X = ($Default + $ADD) * $AddMul * $MUL`
で行うこと。

$Default:_defineのみで弄る     
$ADD:原則として、加減処理のみを入れる    
$AddMul:原則として、和の積の処理のみを入れる   
$MUL:原則として、乗除同士の処理のみを入れる    

Status List    
|object|description|
|:--:|:--:|
|MaxHP|最大HP|

