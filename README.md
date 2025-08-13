# azure-database-lab

# 📘 Resumo sobre Microsoft Azure

Este documento reúne resumos, anotações e dicas sobre o uso do **Microsoft Azure**, com foco na criação e configuração de instâncias de banco de dados, além de conceitos gerais da plataforma.

---

## ☁️ O que é o Microsoft Azure?
O **Microsoft Azure** é a plataforma de computação em nuvem da Microsoft que oferece serviços para **armazenamento, processamento, redes, inteligência artificial e banco de dados**, permitindo o desenvolvimento, hospedagem e gerenciamento de aplicações na nuvem.

---

## 🔑 Principais Conceitos

### 1. **Portal do Azure**
- Interface gráfica acessível via navegador.
- Layout visual é **padronizado** para todos os usuários.
- Permite gerenciar recursos de forma intuitiva, sem precisar usar linha de comando.

### 2. **Recursos Importantes**
- **Máquinas Virtuais (VMs)** – Computadores na nuvem com configurações personalizáveis.
- **Banco de Dados SQL no Azure** – Banco relacional gerenciado, com alta disponibilidade e escalabilidade.
- **Armazenamento no Azure** – Oferece Blob Storage, File Storage e Table Storage.
- **Azure Bastion** – Serviço que permite conexão RDP/SSH segura diretamente pelo portal, sem expor a máquina virtual à internet.
- **Azure Resource Groups** – Agrupamento lógico para organizar e gerenciar recursos.
- **Monitoramento e Métricas** – Ferramentas integradas para análise de desempenho e segurança.

---

## 🖥 Criação de Máquinas Virtuais (VMs) no Azure

As **Máquinas Virtuais** no Azure permitem executar sistemas operacionais e aplicações na nuvem, com recursos configuráveis de CPU, memória, armazenamento e rede. Elas são ideais para simular servidores físicos sem precisar de hardware local.

### 🔹 Passos para Criar uma VM no Azure

1. **Acessar o Portal do Azure**
   - Entrar no [Portal do Azure](https://portal.azure.com) e clicar em *Criar Recurso*.
   - Selecionar **Máquina Virtual**.

2. **Configuração Básica**
   - **Nome da VM**.
   - **Região** (localização física do datacenter).
   - **Sistema Operacional** (Windows, Linux, etc.).
   - **Tamanho** (quantidade de vCPUs e memória RAM).

3. **Autenticação**
   - **Senha** ou **Chave SSH** para acesso seguro.
   - Escolha recomendada: **Chave SSH** para Linux e **Usuário/Senha** para Windows.

4. **Rede**
   - Configurar **Rede Virtual (VNet)** e **Sub-rede**.
   - Definir regras de firewall e portas de acesso (por exemplo, RDP 3389 para Windows ou SSH 22 para Linux).
   - Utilizar **Azure Bastion** para acesso seguro sem expor IP público.

5. **Armazenamento**
   - Escolher tipo de disco (HDD ou SSD).
   - Definir capacidade.

6. **Revisar e Criar**
   - Revisar configurações e confirmar a criação da VM.

---

### 💡 Dicas para Gerenciar VMs no Azure
- Sempre desligue a VM quando não estiver em uso para economizar custos.
- Use **Snapshots** para criar backups rápidos de discos.
- Monitore o desempenho pelo **Azure Monitor**.
- Utilize **Auto-Scaling** quando possível para otimizar recursos.
- Centralize o gerenciamento de VMs usando **Resource Groups**.

---

## 🛠 Configuração de uma Instância de Banco de Dados no Azure

1. **Criar Recurso**
   - Acesse o portal e clique em *Criar Recurso*.
   - Escolha **Banco de Dados SQL** ou outro tipo de banco suportado.
   
2. **Definir Configurações**
   - Nome do servidor e instância.
   - Região de hospedagem.
   - Nível de desempenho (DTUs/vCores).
   - Políticas de backup.

3. **Configurar Acesso**
   - Definir usuário e senha do administrador.
   - Configurar firewall para permitir conexões de IPs específicos.

4. **Testar Conexão**
   - Utilizar ferramentas como SQL Server Management Studio (SSMS) ou Azure Data Studio.

---

## 💡 Dicas de Uso
- Utilize **Resource Groups** para organizar recursos de um mesmo projeto.
- Configure **tags** para facilitar buscas e controle de custos.
- Aproveite o **Azure Cost Management** para monitorar gastos.
- Sempre ative backups automáticos em bancos de dados críticos.
- Use o **Bastion** para aumentar a segurança no acesso remoto a VMs.

---

