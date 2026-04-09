🌾 FarmTech Solutions: Projeto de Agronegócios Digital
Projeto da FIAP integrando Python e R para gestão e análise de dados agrícolas. O sistema realiza a coleta de dados de manejo de lavouras, calcula insumos necessários, exporta os registros e realiza análises estatísticas automatizadas.

🚀 Funcionalidades Fase 1
Sistema de Gestão (CRUD em Python):
Cadastro de lavouras (Café e Soja) com cálculo automático de área em hectares e quantidade de ruas.
Cálculo automatizado de insumos (Fertilizante NPK e Calcário) baseado no tipo de cultura e tamanho da área.
Listagem, atualização e deleção de registros em memória.
Pipeline de Dados: Exportação automática dos registros para um arquivo estruturado .csv.
Análise Estatística (R):
Leitura automatizada do dataset gerado.
Cálculo de Média e Desvio Padrão para áreas e ruas.
Geração de Resumo Estatístico (Summary) contendo Mínimo, Máximo, Mediana e Quartis.
🛠️ Tecnologias Utilizadas
Python 3.x: Lógica de programação, matemática de negócio e manipulação de arquivos (biblioteca nativa csv).
R: Importação de dados e processamento estatístico (funções mean, sd, summary).

🚀Funcionalidades Fase 2
Parte A) Menu de monitoramento da umidade e PH do solo (apenas simulação), os níveis de nutrientes (NPK), a saber:
Cultura do milho
Cidade: Barretos - SP
Nutrientes considerados (N, P, K) : ao alterar um dos itens ou todos, automaticamente é alterado o nível de PH; 
Umidade (simulador com regras do DHT22): atrelada a decisão de ligar ou não o sistema de irrigação (relé azul);
Nível de PH entre 0-14, sendo 7 o neutro. No lugar do sensor de pH, utilizamos um sensor de intensidade de luz chamado LDR (Light Dependent Resistor);
Integração com API Open Weather.
Lógica do pH: o valor do pH é recalculado com uma variação aleatória, simulando a alteração química do solo.
Lógica Umidade: uso de um ponto mediano (50) apenas como parâmetro de simulação. Consideramos um ciclo de 3s como parâmetro para ligar a irrigação ou não.
LDR: é um valor simulado. Os parâmetros são 0- 1023.
Openweather (tirei a API porque estava dando erro ao subir no Gitthub, para rodar o programa basta acrescentar:1cd2b4fb391326826bba1b36fe59eefe) . 
