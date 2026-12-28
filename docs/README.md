# Modelagem do Banco de Dados - Projeto Plantas

## Introdução e objetivo

O objetivo do banco de dados é armazenar informações de dados espectrais (comprimento de onda e refletividade percentual) de vários tipos de árvores e plantas, de forma que facilite a análise e geração de gráficos, como uma curva espectral.

## Escopo do banco de dados

No momento, as funcionalidades que serão comtempladas são:

- Cadastro de espécies: armazena informações compartilhadas por indivíduos da mesma espécie
- Cadastro de amostras: cada registro representa uma árvore individual
- Cadastro de medições armazena os dados espectrais de cada amostra

O que não está contemplado no momento:

- Recebimento automático de dados
- Interface de consulta
- Geração de gráficos

## Conceitos e entidades (tabelas)

### 01 - "Especies"

**O que ela representa:**
Representa as características gerais e taxonômicas de cada espécie de árvore analisada no estudo. Enquanto a tabela de amostras guarda os dados de cada árvore individual, aqui ficam as informações que definem o grupo ao qual ela pertence.

**Qual a sua importância:** 
A criação de uma tabela dedicada às espécies (relacionada às amostras via chave estrangeira) foi adotada para **normalizar o banco de dados** e garantir a qualidade da análise espectral pelos seguintes motivos:

- **Integridade e padronização:** Evita erros de digitação (ex.: cadastrar a mesma planta com nomes diferentes), garantindo que todas as amostras de uma mesma espécie sejam agrupadas corretamente nas análises.
- **Eliminação de redundância:** Os dados taxonômicos e características fixas da planta são armazenados uma única vez, evitando repetição desnecessária a cada nova amostra coletada.
- **Facilidade de manutenção:** Caso alguma informação da espécie precise ser atualizada (como uma revisão taxonômica), a alteração é feita em apenas um registro e refletida automaticamente em todas as amostras vinculadas.

**Que tipo de informação será armazenada nela?**
As informações armazenadas na tabela "Especies" são:

- **id_especie:** Identificador único de cada espécie
- **nome:** Nome da planta
- **classe:** Classificação taxonômica
- **genero:** Gênero botânico
- **especie:** Espécie botânica
- **descricao:** Descrição geral

### 02 - "Amostras"

**O que ela representa:**
Representa os dados de cada árvore individual analisada no estudo. Enquanto a tabela de espécies guarda as informações gerais da planta, cada registro aqui corresponde a um exemplar único avaliado em campo.

**Qual a sua importância:**
Ter uma tabela dedicada às amostras (conectada à tabela de espécies) organiza o acompanhamento do estudo e facilita a consulta dos dados pelos seguintes motivos:

- **Individualização das árvores:** Permite registrar e acompanhar cada árvore separadamente pelo seu código, sem misturar dados de exemplares diferentes da mesma espécie.
- **Localização e data exatas:** Guarda as coordenadas geográficas (latitude e longitude) e o momento em que cada árvore foi avaliada, facilitando o mapeamento e o histórico da coleta.
- **Base para as análises:** Funciona como o ponto de ligação entre a árvore coletada e os resultados das medições feitas nela, mantendo o banco limpo e organizado.

**Que tipo de informação será armazenada nela?**
As informações armazenadas na tabela "Amostras" são:

- **id_amostra:** Identificador único de cada registro
- **id_especie:** Ligação com a espécie à qual a árvore pertence
- **identificacao:** Código ou etiqueta de identificação da árvore (em análise se é de fato importante essa identificação)
- **latitude:** Latitude do local onde a coleta foi feita
- **longitude:** Longitude do local da coleta
- **data_coleta:** Data em que a coleta foi realizada

### 03 - "Medicoes"

**O que ela representa:**
Representa os resultados numéricos obtidos nas análises de cada árvore. Enquanto a tabela de amostras identifica qual árvore foi coletada, esta tabela guarda as leituras feitas nela — ou seja, quanto de luz ela reflete em diferentes faixas.

**Qual a sua importância:**
Separar os dados das medições em uma tabela própria (conectada à tabela de amostras) facilita o trabalho com grandes volumes de números pelos seguintes motivos:

- **Várias leituras por árvore:** Como uma única árvore gera centenas ou milhares de pontos de leitura (um para cada comprimento de onda), essa estrutura permite guardar tudo sem repetir os dados da árvore a cada linha.
- **Organização da curva espectral:** Mantém os pares de comprimento de onda e refletividade estruturados de forma limpa, facilitando a geração de gráficos e comparações.
- **Agilidade nas consultas:** Facilita filtrar faixas específicas de luz ou comparar o comportamento de diferentes árvores e espécies de forma rápida.

**Que tipo de informação será armazenada nela?**
As informações armazenadas na tabela "Medicoes" são:

- **id_medicao:** Identificador único de cada leitura registrada
- **id_amostra:** Ligação com a árvore que foi medida na tabela "Amostras"
- **comprimento_onda:** Faixa do comprimento de onda medida (em µm)
- **refletividade:** Percentual de luz refletida pela amostra (%)

## Modelo conceitual

![Modelo Conceitual](./images/modelo-conceitual.jpeg)

## Modelo lógico

## Relacionamentos entre tabelas

## Regras de negócio e integridade

## Tecnologias utilizadas
