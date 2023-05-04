* # Funções 

* ## def juntar_linha(linha):

Esta função percorre um <Dataframe> agrupando todas as linhas em uma única coluna 'Novo Nome coluna', separando cada célula da linha com uma " , " e retorna uma Nova coluna

Os parâmetros esperados para a execução desta função:
Dataframe_recebe['Novo Nome coluna'] = <Dataframe>.apply(juntar_linha, axis=1)

* ## def procurar_arquivo_Unimed():

Esta função executa um dialogo do sistema para seleção de arquivo, limitando a seleção do arquivo apenas aos formatos "xls" e "xlsx", ela recebe o arquivo com qualquer nome, e cria uma cópia deste arquivo na pasta %temp%, com um novo nome "Relatorio Unimed.xlsx",por padrão deve ser selecionada a planilha de relatórios extraída do site da unimed, se um formato de arquivo não aceito for selecionado, será exibido ao usuário uma mensagem de erro como exemplo abaixo:

![image](https://user-images.githubusercontent.com/131995399/235213985-e10128bf-b902-41c7-a5eb-a4355cd15d07.png)

Exemplo de caixa de seleção de arquivo que é aberta:

![image](https://user-images.githubusercontent.com/131995399/235214190-1c9d365e-6ac9-40ea-a86c-467ae3611ea5.png)

Se nenhum arquivo for selecionado será exibido uma mensagem de avivo como esta abaixo:

![image](https://user-images.githubusercontent.com/131995399/235214534-163c86c5-a322-4d39-8f2a-0df971724bc9.png)


* ## def procurar_arquivo_Netreport():

Esta função executa um dialogo do sistema para seleção de arquivo, limitando a seleção do arquivo apenas aos formatos "xls" e "xlsx", ela recebe o arquivo com qualquer nome, e cria uma cópia deste arquivo na pasta %temp%, com um novo nome "Relatorio Netreport.xlsx",por padrão deve ser selecionada a planilha de relatórios extraída do site do Netreport, se um formato de arquivo não aceito for selecionado, será exibido ao usuário uma mensagem de erro como exemplo abaixo:

![image](https://user-images.githubusercontent.com/131995399/235213985-e10128bf-b902-41c7-a5eb-a4355cd15d07.png)

Exemplo de caixa de seleção de arquivo que é aberta:

![image](https://user-images.githubusercontent.com/131995399/235214190-1c9d365e-6ac9-40ea-a86c-467ae3611ea5.png)

Se nenhum arquivo for selecionado será exibido uma mensagem de avivo como esta abaixo:

![image](https://user-images.githubusercontent.com/131995399/235214534-163c86c5-a322-4d39-8f2a-0df971724bc9.png)

* ## def executar_comparacao(caixa_texto):

Esta função executa todas as conversões e comparações entre as planilhas da Unimed e Netreport e exibe ta caixa de texto diretamente na janela do programa.

Primeira operação que esta Função faz é checar se existe a planilha com o nome "Relatorio Unimed.xlsx" na pasta %temp%, se não for encontrado um erro será exibido .

![image](https://user-images.githubusercontent.com/131995399/235215819-9f84edec-bc30-4b31-b867-337b35fcff64.png)

Se o arquivo existir e estiver na pasta correta %temp, o programa executa as seguintes operações na Planilha de relatório da Unimed:

_**Manipulando Planilha do relário do Unimed**_

1. df = pd.read_excel(temp_path+'\\Relatorio Unimed.xlsx')
Recebe a Planilha "Relatório Unimed" e cria um novo Dataframe com esta planilha 

2. Cria uma cópia da coluna "Nome Beneficiário" 

3. Renomeia esta coluna que contem a cópia da coluna "Nome Beneficiário"  com o nome "Matrícula"

4. Renomeia a coluna "Nome Beneficiário"  para o nome   "Nome"

5. Renomeia a coluna "Valor Item Lib. Pagto "  para o nome   "Valor"

6. Renomeia a coluna "Cód. Item "  para o nome   "Cód.Serviço"

7. Seleciona a Coluna 'Matrícula', e percorre toda a coluna apagando letras de "A-Z", "Ç" e "-" deixando apenas números

8. Seleciona a Coluna 'Nome', e percorre toda a coluna apagando números de "0-9" e "-" deixando apenas Letras

9. Seleciona a Coluna 'Guia', e percorre toda a coluna apagando "-" deixando apenas Números

10. Organiza as colunas na seguinte ordem 'Nome', 'Guia', 'Matrícula', 'Cód.Serviço', 'Valor'

11. Reseta o index do Dataframe

12. Agrupa os pacientes pelo Nome e soma toda coluna "Valor"

13. Cria uma nova coluna utilizando a função  "juntar_linha" agrupando todas as informações dos pacientes em uma única Linha

Para mais detalhes consulte o Código fonte comentado...

_**Manipulando Planilha do relário do Netreport**_

Primeira operação que esta Função faz é checar se existe a planilha com o nome "Relatorio Netreport.xlsx" na pasta %temp%, se não for encontrado um erro será exibido :

![image](https://user-images.githubusercontent.com/131995399/235221186-1fa65385-9dbb-434b-ac0f-6604dcc0588c.png)

Se o arquivo existir e estiver na pasta correta %temp, o programa executa as seguintes operações na Planilha de Relatório da Netreport:

1. Recebe a Planilha "Relatório Netreport" e cria um novo Dataframe com esta planilha;

2. Organiza o data frame apagando as linhas que não são necessárias para a comparação;

3. Renomeia as colunas que estavam com rotulo numérico para rótulo com nome corrigido;

4. Organiza as colunas na seguinte ordem 'Nome', 'Guia', 'Matrícula', 'Cód.Serviço', 'Valor';

5. Ordena a planilha em ordem alfabética A-Z e expande a seleção para todas as colunas;

6. Reseta o index da planilha ;

7. Converte os dados da coluna valor da coluna 'Valor' de 'string' para 'float';

8. Agrupa todos os exames realizados por um mesmo paciente e soma o valor total;

9. Cria uma nova coluna utilizando a função  "juntar_linha" agrupando todas as informações dos pacientes em uma única Linha

10. Renomeia esta coluna para "Comparar"

Para mais detalhes consulte o Código fonte comentado...

_**Cria uma nova Planilha com nome Inconsistências:**_

1. Cria um novo Df que recebe a planilha com os nomes não encontrados chamada 'Inconsistência'

2.Percorre a coluna dos nomes apagando caracteres [0-9],[,],[.] para que fique somente o nome do paciente

3. Reseta o index do DF para começar do 1++

Caso a comparação não possa ser realizada, por seleção incorreta das planilhas um com janela é exibida com seguinte informação:

![image](https://user-images.githubusercontent.com/131995399/236282371-99de0a0b-4f31-4fd5-8d05-ebfc29235fa2.png)

Para mais detalhes consulte o Código fonte comentado...
Fim das operações entre as planilhas com o pandas...


* ## def limpar_comparacao():

Esta função é responsável por apagar os arquivos que são armazenados na pasta %temp% para que seja possível realizar uma nova comparação dentro da janela do programa, ela faz uma verificação na pasta de arquivos temporários procurando pelos determinados arquivos "Inconsistencias.xlsx","Relatorio Netreport.xlsx" e "Relatorio Unimed.xlsx", se estes arquivos existirem dentro desta pasta serão excluídos utilizando "os.remove".
Quando esta função e realizada uma mensagem é apresentada na janela do programa como no exemplo abaixo : 
 
![image](https://user-images.githubusercontent.com/131995399/236262504-126289a5-9db7-45c2-acc6-72de6775b331.png)


* ## def deletar_arquivo():

Esta função é responsável por deletar arquivos temporários que são gerados durante a utilização do programa, quando o programa é fechado a função é ativada e é realizado uma verificação na pasta de arquivos temporários do Windows, se algum dos arquivos que são criados durante o uso do programa ainda existir ele será deletado evitando assim que lixo seja criado durante o uso do programa.

É utilizado como parametros, os caminhos dos arquivos, e é utilizada o os.remove, para que o arquivo seja excluído e o app.destroy para que a exibição dentro da caixa de texto do programa seja limpa.

* ## def block_edit(event):

Esta função e responsável por bloquear a edição da caixa de texto que é exibida na janela do programa, evitando assim que os dados que são exibidos possam ser excluídos por engano durante o uso do programa.

É utilizado como parâmetro um "event" e quando evento é requerido a função é ativada com um return "Break", basicamente o evento é o clique do usuário na caixa de texto e ação é o "Break"

* ##  def exportar_resultado():

Está função é responsável pela exportação do resultado da comparação, caso usuário deseje este relatório, um arquivo .xlsx pode ser gerado.
O relatório só poderá ser exportado somente após a comparação ter sido realizada, caso usuário tente exportar sem realizar a comparação um erro será exibido na tela exemplo abaixo: 

![image](https://user-images.githubusercontent.com/131995399/236269198-4a0bcb2d-439b-444e-91e3-28a94e51812b.png)

Se a comparação for realizada com exito o botao "Exportar resultado" estara coma  cor verde:

![image](https://user-images.githubusercontent.com/131995399/236269794-d99742b6-0d7f-42ea-9d6e-15d314adda6b.png)

Ao clicar um Dialogo será iniciado, perguntando ao usúario aonde deseja salvar o arquivo, que é exportado no formato ".xlsx".

![image](https://user-images.githubusercontent.com/131995399/236270036-ddac0a32-c8b3-4198-b655-9b73111dfc1f.png)

Após a pasta ser escolhida e o usuário clicar em salvar, o arquivo será salvo e a pasta onde foi salvo será aberta com o arquivo selecionado, para fácil visualização.

Esta função esta protegida com Try and Exept, qualquer erro uma mensagem será exibida na tela do usúario exemplo abaixo:

![image](https://user-images.githubusercontent.com/131995399/236271032-ec7c18a5-e43f-45cf-9a4e-65486b64cd10.png)


O parâmetro esperado, é que o arquivo com o nome "Inconsistencias.xlsx", tenha sido criado, ele é criado na para temporária do Windows, após a realização da comparação, se o arquivo existir a caixa de dialogo de exportação de arquivo executado por "filedialog.asksaveasfilename" poderá ser iniciada, com a ação do usuário ao clicar no botão "Exportar Resultado"

* ## def reset_selection(event):

_Esta função é responsável por permitir a seleção do texto na caixa de texto que é exibida na janela do programa, ainda não foi implementada no código fonte em futuras versões já estará disponível._

* ## def selecionar_com_cor(event):

_Esta função é responsável por permitir a seleção do texto na caixa de texto com uma cor personalizada , ainda não foi implementada, em futuras versões já estará disponível._

* ## def pular_linha(coluna,linha):

Esta função é responsável por aplicar um "Paragrafo" na Janela do programa que foi configurada com TKinter.

empty_space recebe um texto vazio ""
empty_space.config recebe a configuração de fonte e tamanho, cor de fundo e cor da letra.
mpty_space.grid recebe a coluna e a linha aonde será aplicada o paragrafo.

Esta função espera como parâmetro o numero da coluna e linha:
Exemplo pular_linha(0,6).

















































