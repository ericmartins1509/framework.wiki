# Estrutura básica de classes, propriedades e suas dependências

## IdentificadorBasico - Entidade principal do projeto. Todas classes devem herdar dela e possui o índice para todas tabelas.
* Identificador (Int32)

## CadastroBasico (IdentificadorBasico) - Entidade com as propriedades básicas de qualquer cadastro.
* Descricao (String)
* Observacao (String)
* Inativo (String)

Cadastro.Master (view Framework.View.MasterPage.Basico.ViewMasterCadastro) - MasterPage com os campos básicos de cadastro, tratamento, controle de tela e persistência.

## CadastroMestre (CadastroBasico) - Entidade principal de cadastro.
CadastroMestre.Master (view Framework.View.MasterPage.Basico.ViewMasterCadastroMestre) - MasterPage principal de cadastros.

Exemplo de utilização - Cadastro de moeda

## CadastroDetalhe (CadastroMestre) - Entidade de cadastro que possui um mestre.
* Meste (cadastroMestre) - ID de um cadastro.

Exemplo de Utilização - Cadastro de uma unidade de conversão, que possui uma moeda como referência (mestre)

## MestreDetalhe (IdentificadorBasico) - Entidade para relacionar dois cadastros.
* Meste (cadastroMestre) - ID de um cadastro.
* Detalhe (cadastroMestre) - ID de um cadastro.
 
## CadastroMestreLista (CadastroMestre) - Entidade de cadastro que possui uma lista de detalhes.
* Detalhes (List<MestreDetalhe>) - Lista de ID de cadastros.

CadastroMestreListaGrid (view Framework.View.MasterPage.Basico.CadastroMestreListaGrid (Framework.View.MasterPage.Basico.CadastroMestreLista)) - 

Exemplo de utilização - 

## CadastroDetalheLista (CadastroMestreLista) - Entidade de cadastro que possui um mestre e uma lista de detalhes.
* Meste (cadastroMestre) - ID de um cadastro.

CadastroDetalheListaGrid (view Framework.View.MasterPage.Basico.CadastroDetalheListaGrid) - 

Exemplo de utilização - 