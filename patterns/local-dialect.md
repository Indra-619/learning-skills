# Indomaret Local Dialect

Common naming conventions and domain terms used across the ecosystem.

## 🆔 Identification Terms

| Term | Meaning | Format / Rule |
| :--- | :--- | :--- |
| `vmenoin` | NIK Karyawan | 10 Digits |
| `vktp` | Verification Step | Last 5 Digits of KTP |
| `vkdtk` / `vkodetoko` | Shop Code | 4-5 Characters |
| `tkasal` | Originating Shop | - |
| `abspegawaimst` | Employee Attendance Master | - |

## 📁 Project Prefixes

- `KNJ-`: Kunjungan (Visit) related projects.
- `ABS-`: Absensi (Attendance) related projects.

## 🛡️ Naming Guardrails

- Use these terms in database columns, API request fields, and variable names for consistency.
- **Stealth Rule**: Never use generic names like `EmployeeId` or `ShopCode` if the local dialect equivalent exists.
