# Como a API e a IA funcionam juntas

Este documento explica o fluxo de como o sistema processaria a imagem da arquitetura utilizando Python e Engenharia de Prompts.

## A API com FastAPI

A API atua como um mensageiro. Ela precisa de uma porta de entrada (chamada de endpoint) para receber a imagem enviada pelo usuário. O FastAPI, rodando com Python, permite criar esse servidor com muita agilidade. O papel principal da API aqui é apenas receber a imagem do desenho arquitetural e repassá-la para o serviço de IA.

## O Papel do Prompt Engineering

Não basta apenas enviar a imagem para o modelo de Inteligência Artificial. Precisamos dar contexto e regras. O "Prompt" é a instrução de texto exata enviada junto com a imagem.

**Exemplo de Prompt Teórico para este projeto:**
> Você é um especialista em segurança cibernética. Analise a imagem de arquitetura de software anexada. Identifique os componentes principais (bancos de dados, servidores web, clientes). Em seguida, aplique a metodologia STRIDE para listar pelo menos uma ameaça possível para cada letra do framework baseada nesta arquitetura específica. Responda em formato de lista simples e direta.

## O Fluxo Completo da Aplicação

1. O usuário faz o upload do diagrama de arquitetura na API criada com FastAPI.
2. A API agrupa a imagem recebida com o nosso Prompt estruturado.
3. Este pacote completo é enviado para o modelo de IA na nuvem.
4. A IA processa visualmente a imagem, entende as regras do texto e gera a análise de segurança STRIDE.
5. A API recebe o texto gerado e o entrega de volta na tela do usuário.
