## Privilege Escalation 

<img width="1557" height="287" alt="image" src="https://github.com/user-attachments/assets/f286b3a9-e37e-4fc2-9cbd-70ff4caf64a6" />


<img width="1365" height="973" alt="image" src="https://github.com/user-attachments/assets/be63c22e-71f2-445b-a4c3-6aaf03c21dda" />


<img width="1312" height="807" alt="image" src="https://github.com/user-attachments/assets/94d56f50-14ab-4ec3-a9be-d538204758fe" />

## SUID Capital `S` vs. Lowercase `s` in Linux Permissions

In Linux file permissions, a **capital `S`** means the **SUID (`4000`) bit is set, but the owner lacks execute (`x`) permission**.

| Permission | Meaning | Effective? |
| :--- | :--- | :--- |
| **`-rwsr-xr-x`** (lowercase `s`) | SUID is set **and** the owner has execute (`x`) permission. | Yes (runs as file owner) |
| **`-rwSr-xr-x`** (uppercase `S`) | SUID is set **without** the owner's execute (`x`) permission. | No (usually a misconfiguration) |

### Fixing or Removing the SUID Bit

* **Activate SUID** by granting execute permission to the owner:
  ```bash
  chmod u+x filename
  ```

* **Remove SUID** if it was set by mistake:
  ```bash
  chmod u-s filename
  ```

<img width="1201" height="635" alt="image" src="https://github.com/user-attachments/assets/03b334bc-4588-462a-b3be-750bfc0ec981" />

<img width="1065" height="771" alt="image" src="https://github.com/user-attachments/assets/455e54cc-8db8-497a-aef8-cda5cd37b88c" />

<img width="1016" height="657" alt="image" src="https://github.com/user-attachments/assets/03fa0400-45c0-4045-a5c5-5a753c97d179" />


