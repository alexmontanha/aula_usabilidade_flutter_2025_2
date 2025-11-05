# Flutter Login App

Um aplicativo Flutter demonstrativo com telas de login e home, desenvolvido como parte da atividade de fixação da disciplina de Usabilidade, Web, Mobile e Games.

## 📱 Sobre o Projeto

Este projeto implementa um sistema básico de login com interface moderna e responsiva, utilizando o tema da **Umbrella Corporation** do universo Resident Evil.

### ✨ Funcionalidades

- **Tela de Login**: Interface elegante com campos de email e senha
- **Validação de Formulário**: Verificação de campos obrigatórios
- **Tela Home**: Perfil do usuário com avatar personalizado
- **Navegação**: Transição fluida entre telas
- **Design Responsivo**: Adaptável a diferentes tamanhos de tela
- **Assets Personalizados**: Fonte Nunito e imagens temáticas

## 🚀 Como Executar

### Pré-requisitos

- Flutter SDK instalado
- Conta no GitHub
- GitHub Codespaces (recomendado) ou ambiente local

### No GitHub Codespaces

1. **Clone este repositório**:
   ```bash
   git clone https://github.com/seu-usuario/flutter-login-app.git
   cd flutter-login-app
   ```

2. **Configure Flutter** (se necessário):
   ```bash
   git clone https://github.com/flutter/flutter.git -b stable
   export PATH="$PATH:`pwd`/flutter/bin"
   flutter config --enable-web
   ```

3. **Execute o projeto**:
   ```bash
   flutter run -d web-server
   ```

4. **Acesse o aplicativo** no endereço mostrado no terminal

### Localmente

1. **Clone o repositório**:
   ```bash
   git clone https://github.com/seu-usuario/flutter-login-app.git
   cd flutter-login-app
   ```

2. **Instale as dependências**:
   ```bash
   flutter pub get
   ```

3. **Execute o aplicativo**:
   ```bash
   flutter run -d chrome
   # ou
   flutter run -d web-server
   ```

## 📂 Estrutura do Projeto

```
lib/
├── assets/              # Recursos (imagens e fontes)
│   ├── Nunito.ttf
│   ├── alucard.jpg
│   ├── leon-avatar.jpg
│   └── umbrella-logo.jpg
├── login/               # Módulo de Login
│   └── login-page.dart
├── home-page.dart       # Tela Home
└── main.dart           # Arquivo principal
```

## 🎨 Design e Interface

### Tela de Login
- **Background**: Gradiente azul elegante
- **Elementos**: Logo circular, campos com sombra, botões estilizados
- **Validação**: Mensagens de erro para campos vazios
- **Interação**: Navegação para home após login válido

### Tela Home
- **Header**: AppBar com título personalizado
- **Perfil**: Avatar circular com informações do usuário
- **Ações**: Botão de logout com retorno à tela de login

## 🛠️ Tecnologias Utilizadas

- **Flutter**: Framework para desenvolvimento multiplataforma
- **Dart**: Linguagem de programação
- **Material Design**: Sistema de design do Google
- **Assets**: Fonte Nunito e imagens personalizadas

## 📚 Tutorial Completo

Para um guia passo a passo detalhado, consulte o arquivo [`tutorial_flutter_codespaces.md`](./tutorial_flutter_codespaces.md) que inclui:

- Configuração do GitHub Codespaces
- Instalação do Flutter
- Criação do projeto do zero
- Implementação das telas
- Configuração de assets
- Deploy e versionamento

## 🔧 Configurações Importantes

### Assets no pubspec.yaml
```yaml
flutter:
  uses-material-design: true
  
  assets:
    - lib/assets/
  
  fonts:
    - family: Nunito
      fonts:
        - asset: lib/assets/Nunito.ttf
```

### Comandos Essenciais
```bash
# Verificar instalação Flutter
flutter doctor

# Habilitar desenvolvimento web
flutter config --enable-web

# Executar no navegador (Codespaces)
flutter run -d web-server

# Executar localmente
flutter run -d chrome

# Build para produção
flutter build web
```

## 🚨 Problemas Comuns

### No GitHub Codespaces
- **Não execute `code .` após criar o projeto** - isso mudará o contexto e perderá o ambiente Flutter
- **Use `flutter run -d web-server`** - o comando `-d chrome` pode não funcionar no Codespaces
- **Aguarde a inicialização** - o Codespaces pode demorar alguns minutos para configurar

### Assets não carregam
- Verifique se os arquivos estão na pasta `lib/assets/`
- Confirme a configuração no `pubspec.yaml`
- Execute `flutter pub get` após modificar o pubspec

## 📖 Próximos Passos

- [ ] Implementar autenticação real (Firebase Auth)
- [ ] Adicionar persistência local (SharedPreferences)
- [ ] Criar mais telas (perfil, configurações)
- [ ] Implementar testes unitários
- [ ] Adicionar internacionalização (i18n)
- [ ] Deploy em produção (GitHub Pages, Netlify)

## 👥 Contribuição

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto é desenvolvido para fins educacionais como parte da disciplina de Usabilidade, Web, Mobile e Games.

## 👨‍🏫 Professor

**Alexandre Montanha**
- Disciplina: Usabilidade, Web, Mobile e Games
- Repositório de referência: [flutter_application_login](https://github.com/alexmontanha/flutter_application_login)

---

📱 **Desenvolvido com Flutter** | 🎯 **Foco em Usabilidade** | 🚀 **GitHub Codespaces Ready**