# Aula 4 — Interfaces gráficas em Java (NetBeans GUI Builder)

Códigos completos e prontos para rodar da aula 4 de Programação Avançada.
Todos os arquivos seguem o mesmo padrão do `NewJDialog` que já usamos em
sala (File > New File > Swing GUI Forms > JDialog Form): uma classe que
estende `javax.swing.JDialog`, com um `initComponents()` gerado pelo
Form Editor (bloco marcado com `//GEN-BEGIN`/`//GEN-END`, que não deve
ser editado à mão) e métodos `jButtonNActionPerformed` para os eventos.

Continuação direta da aula 3: a mesma tabela `produto` do banco
`loja_avancada` (PostgreSQL, criado na aula 2), agora acessada por uma
interface gráfica montada no Design view em vez do console.

## Arquivos

| Arquivo | Bloco | O que demonstra |
|---|---|---|
| `TelaBasicaDialog.java` | 1 | Menor JDialog possível gerado pela IDE: `initComponents()`, `GroupLayout`, `main()` com Nimbus |
| `FormularioDialog.java` | 2 | Campos gerados no Design view: `jTextField1`/`jTextField2`, `getText()`/`setText()` |
| `TabelaDialog.java` | 3 | `jTable1` configurado via "Table Contents..." + `carregarTabela()` escrito à mão |
| `EventosDialog.java` | 4 | `jButton1` ligado pela IDE (duplo-clique) vs. listeners extras ligados à mão (lambda e classe anônima) |
| `ProdutoDialog.java` | 5 | Sistema completo: formulário + tabela + CRUD, com validação (Commons Validator) — o "NewJDialog" da aula, renomeado e com a lógica de banco dentro dos métodos de evento |

## O que é gerado x o que escrevemos

Em todos os arquivos, tudo entre `//GEN-BEGIN:initComponents` e
`//GEN-END:initComponents` é exatamente o que o Form Editor do NetBeans
geraria a partir do Design view — não deve ser editado manualmente,
assim como o aviso no próprio código diz. O resto (corpo dos métodos de
evento, `carregarTabela()`, `validar()`, listeners extras no construtor)
é código que escrevemos por conta própria, do jeito que já fazíamos na
aula 3.

## Pré-requisitos

Os mesmos da aula 3: PostgreSQL rodando localmente, com o banco
`loja_avancada` e a tabela `produto` (criados na aula 2). Ajuste
`URL`, `USUARIO` e `SENHA` no topo de `TabelaDialog.java` e
`ProdutoDialog.java` se o seu ambiente for diferente.

## Como rodar

Com o projeto Maven (`aula4_project`, entregue junto):

```bash
cd aula4_project
mvn compile
mvn exec:java -Dexec.mainClass=br.univates.TelaBasicaDialog
mvn exec:java -Dexec.mainClass=br.univates.FormularioDialog
mvn exec:java -Dexec.mainClass=br.univates.TabelaDialog
mvn exec:java -Dexec.mainClass=br.univates.EventosDialog
mvn exec:java -Dexec.mainClass=br.univates.ProdutoDialog
```

O `pom.xml` já roda `ProdutoDialog` por padrão, então `mvn exec:java`
sozinho também funciona.

## Abrindo no NetBeans

Para editar visualmente no Design view (Matisse), abra o projeto no
NetBeans e clique com o botão direito em qualquer um destes arquivos
`.java` na aba Projects > "Open Type" — como eles não têm o `.form`
companheiro gerado por uma sessão real da IDE, o NetBeans os abre
apenas na aba Source. Se quiser desenhar visualmente a partir daqui,
crie um novo JDialog Form com o mesmo nome e cole o conteúdo de dentro
de `initComponents()`, ou recrie os componentes na paleta seguindo a
tabela de nomes (`jLabelN`, `jTextFieldN`, `jButtonN`) usada em cada
arquivo.
