# Flutter Apps

Monorepo of Flutter and Dart mobile and web application prototypes.

## Projects

| Directory | App | Stack | Description |
| :--- | :--- | :--- | :--- |
| [`idem/`](./idem) | Idem | Flutter, SQLite, Python | Offline-first workstation using local SQLite WAL storage, a FIFO sync queue, and a Kanban workflow. |
| [`finders-keepers/`](./finders-keepers) | Finders Keepers | Flutter, Riverpod, GoRouter, Firebase | Campus lost-and-found mobile prototype with claim verification and chat. |
| [`arete/`](./arete) | Arete | Flutter Web, Riverpod, Supabase | Modular productivity workspace and DSA practice tracker (superseded by [MyOs](https://github.com/Dhyanesh2603/MyOs)). |

## Notes

- Compiled Android `.apk` artifacts were removed from git history during consolidation.
- Firebase and Supabase configuration values in `arete/` are replaced with environment/placeholder values; supply your own credentials before running.
