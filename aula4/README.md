# Aula 4 — Interfaces gráficas em Java (NetBeans GUI Builder)

Códigos completos e prontos para rodar da aula 4 de Programação Avançada.
Todas as telas são **Swing GUI Forms** de verdade: cada uma tem o par
`.form` + `.java`, exatamente como a IDE cria em
File > New File > Swing GUI Forms > JDialog Form. O `.form` é o XML que o
Form Editor lê para desenhar o Design view; o `.java` traz o
`initComponents()` gerado a partir dele (bloco marcado com
`//GEN-BEGIN`/`//GEN-END`, que não deve ser editado à mão) e os métodos
`jButtonNActionPerformed` para os eventos.

Continuação direta da aula 3: a mesma tabela `produto` do banco
`loja_avancada` (PostgreSQL, criado na aula 2), agora acessada por uma
interface gráfica montada no Design view em vez do console.

## Arquivos

Cada linha é um par `.form` (o desenho) + `.java` (o código):

| Tela | Bloco | O que demonstra |
|---|---|---|
| `TelaBasicaDialog` | 1 | Menor JDialog possível gerado pela IDE: `initComponents()`, `GroupLayout`, `main()` com Nimbus |
| `FormularioDialog` | 2 | Campos arrastados da paleta: `jTextField1`/`jTextField2`, `getText()`/`setText()` |
| `TabelaDialog` | 3 | `jTable1` configurado via "Table Contents..." + `carregarTabela()` escrito à mão |
| `EventosDialog` | 4 | `jButton1` ligado pela IDE (duplo-clique) vs. listeners extras ligados à mão (lambda e classe anônima) |
| `ProdutoDialog` | 5 | Sistema completo: formulário + tabela + CRUD, com validação (Commons Validator) — o "NewJDialog" da aula, renomeado e com a lógica de banco dentro dos métodos de evento |

## O que é gerado x o que escrevemos

Em todos os arquivos, tudo entre `//GEN-BEGIN:initComponents` e
`//GEN-END:initComponents` é o que o Form Editor gera a partir do `.form`
— não deve ser editado manualmente, assim como o aviso no próprio código
diz. Mexer no Design view reescreve esse bloco.

O resto é código nosso, e fica **fora** do bloco gerado: corpo dos
métodos de evento, `carregarTabela()`, `validar()` e os listeners extras
no construtor. É por isso que o `EventosDialog` consegue misturar as duas
coisas na mesma tela — só o `jButton1` tem `<EventHandler>` no `.form`;
os outros dois botões são ligados à mão no construtor.

## Abrindo no NetBeans

Abra o projeto (`aula4`) e dê duplo-clique em qualquer uma
das telas na aba Projects. Como o `.form` está junto do `.java`, a IDE
abre com as abas **Source** e **Design** — o Design view mostra a tela
montada, e você pode arrastar componentes, mudar textos e gerar eventos
com duplo-clique normalmente.

## Pré-requisitos

Os mesmos da aula 3: PostgreSQL rodando localmente, com o banco
`loja_avancada` e a tabela `produto` (criados na aula 2, pelos scripts
em `aula2/`). As credenciais estão no topo de `TabelaDialog.java` e
`ProdutoDialog.java` — usuário `postgres`, senha `postgres`. Ajuste
`URL`, `USUARIO` e `SENHA` se o seu ambiente for diferente.

Se der erro ao abrir, o SQLState diz onde está o problema:
`08001` o servidor não está no ar, `28P01` senha errada,
`3D000` o banco `loja_avancada` não existe (rode os scripts da aula 2),
`42P01` a tabela `produto` não existe.

Todo acesso ao banco usa `PreparedStatement`, inclusive os SELECTs sem
parâmetro — é o padrão da disciplina desde a aula 3.

Só o bloco 3 (`TabelaDialog`) e o bloco 5 (`ProdutoDialog`) usam banco.
Os blocos 1, 2 e 4 rodam sem nada instalado além do JDK.

## Como rodar

```bash
cd aula4
mvn compile
mvn exec:java -Dexec.mainClass=br.univates.TelaBasicaDialog
mvn exec:java -Dexec.mainClass=br.univates.FormularioDialog
mvn exec:java -Dexec.mainClass=br.univates.TabelaDialog
mvn exec:java -Dexec.mainClass=br.univates.EventosDialog
mvn exec:java -Dexec.mainClass=br.univates.ProdutoDialog
```

O `pom.xml` já roda `ProdutoDialog` por padrão, então `mvn exec:java`
sozinho também funciona.
