# ELO - Assistente Digital Evolutivo

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-039BE5?style=for-the-badge&logo=Firebase&logoColor=white)

## 📱 Sobre o Projeto

ELO é um assistente digital com personalidade que evolui conforme a interação com o usuário. Desenvolvido em Flutter com foco em multiplataforma (Android, iOS e futuramente Web/Desktop via Flutter WebAssembly).

### 🎯 Características Principais

- **Mascote Evolutivo**: Um companheiro digital que cresce e evolui baseado nas interações
- **Rastreamento de Humor**: Sistema completo de monitoramento emocional com análises e insights
- **Interface Moderna**: Design responsivo e animações fluidas
- **Armazenamento Offline**: Funciona sem conexão usando Hive para persistência local
- **Arquitetura Escalável**: Estrutura modular preparada para futuras expansões

## 🏗️ Arquitetura

### Estrutura de Pastas

```
lib/
├── main.dart                 # Ponto de entrada da aplicação
├── core/                     # Funcionalidades centrais
│   ├── theme/               # Temas e estilos
│   ├── constants/           # Constantes globais
│   └── services/            # Serviços compartilhados
├── data/                    # Camada de dados
│   ├── models/             # Modelos de dados
│   └── repositories/       # Repositórios de dados
├── modules/                 # Módulos funcionais
│   ├── home/               # Tela principal
│   ├── settings/           # Configurações
│   ├── stats/              # Estatísticas
│   ├── mood/               # Rastreamento de humor
│   ├── setup/              # Configuração inicial
│   ├── about/              # Informações do app
│   └── error/              # Tratamento de erros
├── widgets/                 # Componentes reutilizáveis
└── routes/                  # Gerenciamento de rotas

assets/
├── images/                  # Imagens e ícones
├── audio/                   # Arquivos de áudio
└── animations/              # Animações
```

### Padrões Arquiteturais

- **Repository Pattern**: Abstração da camada de dados
- **Provider Pattern**: Gerenciamento de estado
- **Component-Based**: Widgets reutilizáveis e modulares
- **Feature-Based Structure**: Organização por funcionalidades

## 🚀 Tecnologias Utilizadas

### Core
- **Flutter**: Framework principal para desenvolvimento multiplataforma
- **Dart**: Linguagem de programação
- **Provider**: Gerenciamento de estado
- **Hive**: Banco de dados local NoSQL

### UI/UX
- **Material Design**: Design system do Google
- **Custom Animations**: Animações personalizadas
- **Responsive Design**: Interface adaptável

### Futuras Integrações
- **Firebase**: Backend e autenticação
- **Supabase**: Alternativa ao Firebase
- **ARCore/ARKit**: Realidade aumentada
- **WebRTC**: Comunicação P2P
- **TensorFlow Lite**: IA embarcada
- **Flutter Blue**: Conectividade Bluetooth

## 📦 Dependências

### Principais
```yaml
dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.6
  provider: ^6.1.1
  hive: ^2.2.3
  hive_flutter: ^1.1.0
  flutter_svg: ^2.0.9
  shared_preferences: ^2.2.2
  flutter_local_notifications: ^16.3.0
  firebase_core: ^2.24.2
  firebase_auth: ^4.15.3
  flutter_blue_plus: ^1.30.0
```

### Desenvolvimento
```yaml
dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^3.0.0
  hive_generator: ^2.0.1
  build_runner: ^2.4.7
```

## 🛠️ Configuração do Ambiente

### Pré-requisitos
- Flutter SDK (versão 3.16.0 ou superior)
- Dart SDK (versão 3.2.0 ou superior)
- Android Studio / VS Code
- Git

### Instalação

1. **Clone o repositório**
   ```bash
   git clone https://github.com/seu-usuario/elo-app.git
   cd elo-app
   ```

2. **Instale as dependências**
   ```bash
   flutter pub get
   ```

3. **Gere os arquivos necessários**
   ```bash
   flutter packages pub run build_runner build
   ```

4. **Execute o aplicativo**
   ```bash
   flutter run
   ```

## 📱 Funcionalidades

### ✅ Implementadas

#### 🏠 Tela Principal
- Apresentação do mascote ELO
- Indicadores de nível e experiência
- Ações rápidas (alimentar, descansar, conversar)
- Mensagens contextuais do mascote

#### 😊 Sistema de Humor
- Registro diário de humor com emojis
- Histórico completo de registros
- Análises e padrões comportamentais
- Recomendações personalizadas
- Dicas de bem-estar

#### 📊 Estatísticas
- Progresso do mascote
- Gráficos de evolução
- Conquistas e marcos
- Análise de tendências

#### ⚙️ Configurações
- Preferências de notificação
- Temas claro/escuro
- Configurações de som e vibração
- Gerenciamento de dados

#### ℹ️ Informações
- Sobre o aplicativo
- Créditos e tecnologias
- Links úteis
- Informações de versão

### 🔄 Em Desenvolvimento

#### 🤖 IA Embarcada
- Personalidade adaptativa do mascote
- Respostas contextuais inteligentes
- Aprendizado baseado em interações

#### 🌐 Conectividade
- Sincronização em nuvem
- Backup automático
- Compartilhamento de conquistas

#### 📱 Recursos Avançados
- Integração com smartwatch
- Notificações inteligentes
- Widgets para tela inicial

### 🚀 Futuras Expansões

#### 🥽 Realidade Mista
- Visualização AR do mascote
- Interações em realidade aumentada
- Jogos e atividades imersivas

#### 🔗 Comunicação P2P
- Conexão entre dispositivos
- Troca de mascotes
- Atividades colaborativas

#### 🧠 IA Avançada
- Reconhecimento de voz
- Processamento de linguagem natural
- Análise comportamental preditiva

## 🎨 Design System

### Cores Principais
- **Primary**: `#6366F1` (Índigo)
- **Secondary**: `#EC4899` (Rosa)
- **Success**: `#10B981` (Verde)
- **Warning**: `#F59E0B` (Âmbar)
- **Error**: `#EF4444` (Vermelho)
- **Info**: `#3B82F6` (Azul)

### Tipografia
- **Fonte Principal**: System Default
- **Tamanhos**: 12px, 14px, 16px, 18px, 20px, 24px, 32px
- **Pesos**: Regular (400), Medium (500), Bold (700)

### Componentes
- **Botões**: Elevados, Outlined, Text
- **Cards**: Elevation 2-8, Border Radius 12px
- **Inputs**: Outlined, Filled
- **Navegação**: Bottom Navigation, Drawer, Tabs

## 🧪 Testes

### Executar Testes
```bash
# Testes unitários
flutter test

# Testes de integração
flutter test integration_test/

# Testes com coverage
flutter test --coverage
```

### Estrutura de Testes
```
test/
├── unit/
│   ├── models/
│   ├── repositories/
│   └── services/
├── widget/
│   ├── components/
│   └── screens/
integration_test/
├── app_test.dart
└── flows/
```

## 📱 Build e Deploy

### Android
```bash
# Debug
flutter build apk --debug

# Release
flutter build apk --release
flutter build appbundle --release
```

### iOS
```bash
# Debug
flutter build ios --debug

# Release
flutter build ios --release
```

### Web
```bash
# Build para web
flutter build web --release
```

## 🤝 Contribuição

### Como Contribuir

1. **Fork o projeto**
2. **Crie uma branch para sua feature**
   ```bash
   git checkout -b feature/nova-funcionalidade
   ```
3. **Commit suas mudanças**
   ```bash
   git commit -m 'Adiciona nova funcionalidade'
   ```
4. **Push para a branch**
   ```bash
   git push origin feature/nova-funcionalidade
   ```
5. **Abra um Pull Request**

### Padrões de Código

- Siga as convenções do Dart/Flutter
- Use `flutter analyze` para verificar o código
- Mantenha cobertura de testes acima de 80%
- Documente funções públicas
- Use nomes descritivos para variáveis e funções

### Commit Messages

- `feat:` nova funcionalidade
- `fix:` correção de bug
- `docs:` documentação
- `style:` formatação
- `refactor:` refatoração
- `test:` testes
- `chore:` tarefas de manutenção

## 📄 Licença

Este projeto está licenciado sob a Licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 👥 Equipe

- **Desenvolvedor Principal**: Evandro Vieira
- **Design**: Equipe ELO
- **QA**: Equipe ELO

## 📞 Contato

- **Email**: suporte@elo-app.com
- **Website**: [www.elo-app.com](https://www.elo-app.com)
- **GitHub**: [github.com/elo-app](https://github.com/elo-app)

## 🙏 Agradecimentos

- Comunidade Flutter
- Equipe do Firebase
- Contribuidores open source
- Beta testers

---

**ELO** - Seu companheiro digital que evolui com você! 🚀✨