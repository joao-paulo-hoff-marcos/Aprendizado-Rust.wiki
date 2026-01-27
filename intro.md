# minhas experiencias com rust
## minha primeira experiencia de teste com o 'hello world'
```rust
fn main() {
    println!("Hello, world!");
}
```
eu vou explicar por partes.

fn main:
- define a função principal do programa. em programas executaveis em rust, a execuçao sempre começa por essa função
- A fn main é o ponto inicial da execução desse e dos proximos programas, quando o programa é executado, o codigo dentro da main roda, começando pelo println!.

() Para que esses parenteses servem?

-os parenteses fazem parte da sintaxe de uma função e servem para indicar os parametros que ela recebe no caso de main(), eles estão vazios porque a função não recebe nehum tipo de argumento
  -  sintaxe significa jeito certo de escrever uma palavra de forma certa por exemplo
  -  gosto eu sorvete de, as palavras estão certas a sintaxe errada.

{} Chaves
-
- Elas determinam quando começa e termina o codigo.
- que, nesse caso, é o println("hello, world!") as chaves definem um bloco de codigo. elas indicam onde o codigo da função começa ou termina. em rust as chaves sempre serão usadas para delimitar o corpo da função.


o que é println
-

-é uma macro que que imprime texto no terminal. ela tambem quebra uma linha após imprimir o texto


("Hello world")
-
É uma string que é isso que vai ser reproduzir no terminal com a println (ou qualquer uma que você use para passar para o terminal).





## compilar é diferente de executar.
rustc main.rs
-
antes de executar um programa (nesse caso "hello world") você tem que compilar ele usando o compilador rust digitando "rustc" e passando o nome do arquivo source que você criou nesse caso o main.rs por isso que "rustc main.rs" tem que digitar isso no terminal depois de criar o arquivo.