# Radar de Notícias

Este projeto é um aplicativo em desenvolvimento que visa criar um "Radar de Notícias Inteligente". Seu objetivo principal é automatizar a busca, curadoria e geração de conteúdo de notícias para plataformas de microblog, como o Instagram, utilizando inteligência artificial.

## Funcionalidades Atuais

*   **Interface de Usuário (Streamlit)**: Permite a interação do usuário para configurar preferências e visualizar notícias.
*   **Busca de Notícias**: Integração com o Google News RSS para buscar notícias com base em editoriais, assuntos, locais e janelas de tempo.
*   **Pontuação de Relevância**: Um sistema inicial de pontuação de notícias baseado em palavras-chave e locais.
*   **Integração com IA (Google Gemini)**: Utiliza a API Gemini para gerar resenhas de notícias, seguindo diretrizes editoriais configuráveis.
*   **Persistência de Dados**: Armazena configurações de perfil, histórico de uso da IA e agenda de publicações em arquivos JSON.
*   **Controle de Cota de IA**: Limite diário de uso da API Gemini para gerenciamento de recursos.

## Como Funciona

O aplicativo é dividido em três abas principais:

1.  **Radar**: Onde o usuário pode configurar os parâmetros de busca de notícias (editorial, janela de tempo, local, assunto) e disparar a busca. Os resultados são exibidos em um ranking de relevância.
2.  **Redação**: Permite ao usuário selecionar uma notícia do ranking, escolher um canal de publicação (ex: Instagram) e gerar um texto de resenha utilizando a IA Gemini, com base nas configurações de perfil.
3.  **Perfil**: Onde o usuário pode personalizar as diretrizes editoriais para a geração de texto pela IA, como nome do portal, nome do redator, estilo de escrita, número de linhas e intenção comunicativa.

## Próximos Passos e Oportunidades de Melhoria

O projeto está em fase inicial e possui um grande potencial de evolução. Algumas áreas chave para desenvolvimento futuro incluem:

*   **Diversificação de Fontes de Notícias**: Integrar outras APIs de notícias para maior abrangência.
*   **Mecanismo de Agendamento**: Implementar buscas automáticas e periódicas de notícias.
*   **Aprimoramento da Relevância com IA**: Utilizar técnicas mais avançadas de IA (ex: embeddings, similaridade semântica) para uma curadoria de notícias mais inteligente e personalizada.
*   **Geração de Conteúdo Otimizado para Instagram**: Refinar os prompts da IA para gerar textos mais adequados ao formato do Instagram (hashtags, emojis, quebras de linha) e integrar a geração de imagens com IA.
*   **Melhorias Técnicas**: Refatoração de dados, tratamento de erros mais robusto e implementação de testes automatizados.

## Instalação e Execução (Local)

### Pré-requisitos

*   Python 3.x
*   Uma chave de API do Google Gemini (configurada como `GEMINI_API_KEY` nos `st.secrets` do Streamlit ou como variável de ambiente).

### Passos

1.  Clone este repositório:
    ```bash
    git clone https://github.com/admequipfree/radar-noticias.git
    cd radar-noticias
    ```
2.  Crie um ambiente virtual (opcional, mas recomendado):
    ```bash
    python -m venv venv
    source venv/bin/activate  # No Windows: `venv\Scripts\activate`
    ```
3.  Instale as dependências:
    ```bash
    pip install -r requirements.txt
    ```
4.  Configure sua chave de API do Gemini. Para desenvolvimento local, você pode criar um arquivo `.streamlit/secrets.toml` na raiz do projeto com o seguinte conteúdo:
    ```toml
    GEMINI_API_KEY="SUA_CHAVE_API_AQUI"
    ```
    Substitua `SUA_CHAVE_API_AQUI` pela sua chave real.
5.  Execute o aplicativo Streamlit:
    ```bash
    streamlit run app.py
    ```

O aplicativo será aberto no seu navegador padrão.
