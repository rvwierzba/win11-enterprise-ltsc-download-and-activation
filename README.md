# Windows 11 IoT Enterprise LTSC 2024 — ISO & Licenciamento

Repositório com links de referência para download da imagem oficial (en-US) do **Windows 11 IoT Enterprise LTSC 2024** e arquivos de certificado de licença (`SKU` / `xrm-ms`) para configuração de ambiente e ativação via KMS.

---

## Download da ISO

* **Edição:** Windows 11 IoT Enterprise LTSC 2024 (x64)
* **Idioma:** Inglês (en-US)
* **Arquivo:** `en-us_windows_11_iot_enterprise_ltsc_2024_x64_dvd_f6b14814.iso`
* **Página no Internet Archive:** [Acessar detalhes](https://archive.org/details/windows-11-iot-enterprise-ltsc-2024)
* **Download Direto:** [Baixar ISO](https://archive.org/download/windows-11-iot-enterprise-ltsc-2024/en-us_windows_11_iot_enterprise_ltsc_2024_x64_dvd_f6b14814.iso)

---

## Estrutura do Repositório

```text
.
├── EnterpriseS/        # Certificados de licença (.xrm-ms) para edição EnterpriseS (LTSC)
├── csvlk-pack/         # Pacote de certificados KMS Host (CSVLK)
├── auto-copy.exe       # Utilitário compilado para cópia dos arquivos de licença
├── main.go             # Código-fonte do utilitário de cópia em Go
├── go.mod              # Definição do módulo Go
└── cmd.txt             # Comandos de referência para aplicação via slmgr
