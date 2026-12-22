# Processador RISC-V em FPGA – IES IMPACT IEEE

Projeto de um processador de 32 bits baseado na arquitetura RISC-V, desenvolvido pela equipe IES IMPACT IEEE, na UFRN. O núcleo é descrito em HDL, verificado por simulação e implementado em FPGA.

## Objetivos
- Implementar o conjunto de instruções base RV32I
- Começar com uma versão monociclo e evoluir para pipeline
- Verificar o núcleo com testbenches e programas de teste
- Executar programas em C ou Assembly na FPGA
- Documentar o projeto para que possa ser reproduzido

## Plataforma prevista
Verilog ou SystemVerilog. Placa FPGA a definir.

## Estrutura do repositório
- `rtl/` – código HDL do processador
- `tb/` – testbenches
- `sw/` – programas de teste em C e Assembly
- `fpga/` – constraints e scripts de síntese
- `docs/` – arquitetura, diagramas e registro de decisões

## Status
Em desenvolvimento (fase inicial).
