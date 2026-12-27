# Trabalhando com Bibliotecas externas

Para utilizar bibliotecas externas, basta utilizar a palavra-chave <mark style="color:blue;">`Chame a função`</mark>, juntamente com o nome da função (case-sensitive, entre aspas duplas) e "da biblioteca" junto com o nome da biblioteca (entre aspas duplas) . Exemplos:

<mark style="color:blue;">`Chame a função`</mark>` ``"CloseClipboard" da biblioteca` `"user32.dll" .`

Caso seja necessário repassar argumentos para a função, utilize a palavra-chave <mark style="color:green;">**com**</mark>.

<mark style="color:blue;">`Chame a função`</mark>` ``"OpenClipboard" da biblioteca "user32.dll"`` `<mark style="color:green;">`com`</mark>`a janela principal do programa.`

Para obter o valor de retorno da função que foi invocada, utilize a palavra-chave <mark style="color:purple;">**solicitando**</mark>.

<mark style="color:blue;">`Chame a função`</mark>` ``"GetClipboardData" da biblioteca "user32.dll"`` `<mark style="color:green;">`com`</mark>`o formato de texto`` `_<mark style="color:purple;">`solicitando`</mark>_` ``um número identificador.`
