## Processamento Automatizado de Imagens de Drone com NodeODM

Este sistema automatiza o processamento de imagens de drone usando o NodeODM. Ele monitora um diretório, envia novas imagens para processamento no NodeODM e baixa os resultados automaticamente.

**Autor:** Sandro Klippel

**Versão:** 0.0.1

**Contato:** sandroklippel@gmail.com

### Instalação

1. **Requisitos:**
   * Python 3.x
   * NodeODM instalado e configurado
   * Biblioteca `pynodeodm` (instale com `pip install pynodeodm`)

2. **Configuração:**
   * Crie um arquivo de configuração `config.yaml` com as informações de acesso ao NodeODM (host, porta, token).
   * Defina o diretório a ser monitorado e o diretório de destino para os resultados.

### Tutorial de Uso

1. **Inicie o Monitoramento:**
   * Execute o script `drone_processing.py`.
   * O script iniciará um loop infinito, monitorando o diretório especificado.

2. **Adicione Imagens:**
   * Coloque as imagens de drone no diretório monitorado.
   * O script detectará automaticamente as novas imagens.

3. **Processamento no NodeODM:**
   * O script enviará as imagens para o NodeODM para processamento.
   * Você pode acompanhar o progresso das tarefas no painel do NodeODM.

4. **Download dos Resultados:**
   * Quando o processamento for concluído, o script baixará os resultados para o diretório de destino.

### Estrutura do Código

* `config.yaml`: Arquivo de configuração.
* `drone_processing.py`: Script principal.
* `process_task.py`: Funções para interagir com o NodeODM.
* `utils.py`: Funções utilitárias.

### Funções Principais

* `is_valid_dir(output_dir)`: Verifica se o diretório de saída é válido.
* `process_new_files(node, new_files)`: Processa novas imagens encontradas no diretório.
* `download_assets(task, completed, destination, dn)`: Faz o download dos resultados.

### Exemplo de Uso

```bash
python drone_processing.py
```

### Observações

* Certifique-se de que o NodeODM esteja funcionando corretamente antes de executar o script.
* Verifique os logs para acompanhar o progresso e identificar possíveis erros.
* Personalize o arquivo de configuração de acordo com suas necessidades.

### Licença

Este projeto é licenciado sob a licença MIT. Consulte o arquivo `LICENSE` para obter mais detalhes.
