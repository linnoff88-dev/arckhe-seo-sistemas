# Exemplo — gsc-historico

- `entrada/`: CSV **reais** do `gsc_semanal.py` para arckhe e arckhe.pro, semanas de 16/09 a 11/10/2026 (cópia de `~/projetos/inemaseo/data/gsc/`). Retirada uma linha cuja consulta parecia nome de pessoa.
- `saida-arckhe/`, `saida-arckhe.pro/`: relatório gerado de verdade com os comandos abaixo.

```bash
cd ferramentas/gsc-historico
python3 gsc_historico.py importar ../../exemplos/gsc-historico/entrada --db /tmp/gsc.sqlite
python3 gsc_historico.py relatorio --db /tmp/gsc.sqlite --site arckhe --saida ../../exemplos/gsc-historico/saida-arckhe
python3 gsc_historico.py relatorio --db /tmp/gsc.sqlite --site arckhe.pro  --saida ../../exemplos/gsc-historico/saida-arckhe.pro
```

O banco SQLite não vai para o repositório (`.gitignore`); o comando acima recria.
