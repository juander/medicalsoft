# medicalsoft

Sistema desktop de gestão de clínicas em C++ com Qt, feito em dupla.

[English](README.en.md)

[Página do projeto](https://juander.github.io/medicalsoft/) · [Documentação no GitBook](https://juanhenriquers.gitbook.io/medicalsoft/)

## Problema

Reunir pacientes, colaboradores, agenda, relatórios e estoque de uma clínica em um programa que roda sem internet.

## Como rodar

No Windows, baixe e execute o [instalador](installer-medicalsoft.exe).

A partir do código, com Qt 6 (ou 5) e CMake:

1. Abra `clinica_cpp/CMakeLists.txt` no Qt Creator e compile.
2. Copie `clinica_cpp/banco_clinica.db` para a mesma pasta do executável gerado.
3. Execute.

O sistema pede login; o banco de demonstração traz usuários de teste na tabela `tb_usuarios`. O caminho do banco é montado no formato do Windows.

## Decisões técnicas

- Janelas separadas por área, com comunicação por sinais e slots.
- SQLite local, sem servidor.
- Consultas com parâmetros.

## Stack

C++17, Qt (Widgets e SQL), CMake, SQLite.

## Autoria

Projeto acadêmico em dupla (2025) de Juan Henrique Aguiar Paes e [levirbss](https://github.com/levirbss), com cerca de metade dos commits cada.

## Licença

[Apache 2.0](LICENSE).
