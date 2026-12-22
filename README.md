# Calculadora de Rota, Tempo e Cobrança Rápida (APK via GitHub Actions)

Aplicativo Android 100% offline para calcular deslocamento, taxa mínima, KM extra, hora parada (com cronômetro integrado), saída/retorno e histórico financeiro do dia.

## Estrutura da Pasta
```
calculadora-rota-rapida/
├── .github/
│   └── workflows/
│       └── build-apk.yml
├── www/
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── capacitor.config.json
├── package.json
├── .gitignore
└── README.md
```

## Como gerar e baixar o APK no GitHub Actions

1. Crie um repositório novo no GitHub (público ou privado).
2. Envie **todo o conteúdo** desta pasta para a raiz do repositório (inclusive a pasta oculta `.github/workflows/build-apk.yml`).
   - Pelo terminal (recomendado):
     ```bash
     cd calculadora-rota-rapida
     git init
     git branch -M main
     git add .
     git commit -m "App Calculadora de Rota + workflow APK"
     git remote add origin https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git
     git push -u origin main
     ```
   - Pelo navegador (Upload files): ative a opção de mostrar arquivos ocultos no computador para garantir que a pasta `.github` suba junto.
3. No GitHub, abra a aba **Actions**.
4. O workflow **Build Android APK** iniciará automaticamente (ou clique nele e aperte **Run workflow**).
5. Quando terminar com o ícone verde, abra a execução concluída e role até **Artifacts**.
6. Clique em **Calculadora-Rota-Rapida-APK** para baixar o `.zip`.
7. Extraia o `.zip` e instale o arquivo `Calculadora-Rota-Rapida.apk` no seu Android.
