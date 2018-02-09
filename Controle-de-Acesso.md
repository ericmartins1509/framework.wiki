# Classes para o controle de acesso de usuário.

* ## Funcao (CadastroMestre) - Cadastro de todas telas utilizadas pelo projeto.
* Link (String) - caminho da tela.

* ## Perfil (CadastroMestreLista) - Perfis de acesso e suas permissões de acesso das funções.

### Permissao (MestreDetalhe) - relaciona o perfil (mestre) com a função (detalhe).
* Consultar (Boolean) - 
* Gravar (Boolean) - 
* Excluir (Boolean) - 

* ## Usuario (CadastroDetalheLista) - Cadastra login relacionado com uma pessoa (Mestre) e uma lista de perfis (detalhe)
* Senha (String) - 

### RelacionamentoUsuarioPerfil (MestreDetalhe) - relaciona o usuário (Mestre) com um perfil (detalhe).