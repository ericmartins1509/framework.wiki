# Cadastros que sempre existirão e possuem diversas funções no projeto.

* ## TipoDocumento (CadastroMestre) - Cadastra os tipos de documentos que poderão ser utilizados no sistema.

Exemplo de utilização - cadastrar origens de nomes (RG, CPF, CNPJ, etc).

* ## TipoPessoa (CadastroMestreLista) - Cadastro que possui uma lista de tipos de documento relacionados.

### RelacionamentoTipoPessoaTipoDocumento (MestreDetalhe) - relaciona o id do Tipo de Pessoa (Mestre) com os seus documentos(Detalhe).
* Obrigatorio (Boolean) - Informar se o documento informado será obrigatório.

Exemplo de utilização - Relacionar uma pessoa com os documentos que ela utiliza (Pessoa física possui CPF e RG).

* ## Pessoa (CadastroMestre) - Cadastro que pode ser utilizado para clientes, fornecedores, usuários, etc.
* TipoPessoa (TipoPessoa) - Cadastro do tipo de pessoa, carrega lista de documentos a serem informados.
* Documentos (List<PessoaDocumento>)
* Enderecos (List<PessoaEndereco>) 
* Emails (List<PessoaEmail>)
* Telefones (List<PessoaTelefone>)

Exemplo de utilização - 