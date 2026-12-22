# medicalsoft

Desktop clinic management system in C++ with Qt, built by two people.

[Português](README.md)

[Project page](https://juander.github.io/medicalsoft/) · [GitBook documentation](https://juanhenriquers.gitbook.io/medicalsoft/)

## Problem

Bring a clinic's patients, staff, schedule, reports and stock into one program that runs without internet.

## Running

On Windows, download and run the [installer](installer-medicalsoft.exe).

From source, with Qt 6 (or 5) and CMake:

1. Open `clinica_cpp/CMakeLists.txt` in Qt Creator and build.
2. Copy `clinica_cpp/banco_clinica.db` into the same folder as the built executable.
3. Run.

The system asks for a login; the demo database has test users in the `tb_usuarios` table. The database path is built in Windows format. The interface is in Portuguese.

## Technical decisions

- One window per area, communicating through signals and slots.
- Local SQLite, no server.
- Parameterised queries.

## Stack

C++17, Qt (Widgets and SQL), CMake, SQLite.

## Authorship

Two-person academic project (2025) by Juan Henrique Aguiar Paes and [levirbss](https://github.com/levirbss), with about half of the commits each.

## License

[Apache 2.0](LICENSE).
