# Name Define
フォルダ名:snake_case    
object,tag,scoreholder,CustomNBT,team:PascalCase,UPPERCASE(四文字以下)    
score_holderは先頭に`$`をつける    
# Calculation Define
特定の処理内で完結しない全ての計算式は原則として    
`X = ($BASE + $ADD) * $MUL`
で行うこと。

$Base:原則として弄らない    
$ADD:原則として加減処理のみを入れる    
$MUL:原則として乗除処理のみを入れる    