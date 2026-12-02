---
sidebar_position: 5
---

# Add New Databases

When new databases are created on a server the agent already monitors, add them with `logstag-agent discover`. The command lists the databases on each monitored server, shows only the ones no target monitors yet, and adds the ones you pick as new targets. It uses the logins that are already saved, so you do not type a host, port, or password again.

## Before You Start

- The command is in agent version 1.0.143 and later. Check the version with `logstag-agent --version`. Update an older agent first; see [Upgrades](./upgrades.md).
- Run the command on the agent host: with `sudo` on Linux, or from an Administrator PowerShell on Windows. Saved passwords are encrypted for that host, and the command writes the agent configuration file.
- The monitoring login must be able to connect to the new databases. Give it the same access it has on the databases it already monitors. See the setup page of each engine.
- For Oracle, have a login to the CDB root ready. See [Oracle](#oracle) below.

## Run the Command

Linux:

```bash
sudo /opt/logstag-agent/bin/logstag-agent discover
```

Windows:

```powershell
& "$env:ProgramFiles\Logstag Agent\bin\logstag-agent.exe" discover
```

The command:

1. Groups the saved targets by server: the same engine, port, and machine. A server written as `localhost` in one target and as its IP address in another is one server.
2. Lists the databases of each server with a saved login, and shows the ones no target monitors yet. System databases, and databases that are offline or closed, are left out.
3. Asks which ones to add: all of them, a few, or none.
4. Checks that the saved login can connect to each one. It skips a database the login cannot connect to or read, and says why and what to fix.
5. Shows the new targets and asks before it saves them.
6. Copies the configuration file to `<file>.<date-time>.bak`, then adds the new targets at the end of the file. Existing settings, targets, and comments stay as they are. If the agent cannot load the new file, the command puts the old one back.
7. Offers to restart the agent service. The agent reads its targets only when it starts, so it monitors the new databases after the restart.

A new target copies the login, password, and platform of a target on the same server. Its name follows the `configure` pattern, `<host>_<database>`, with a number added when that name is already taken.

Example:

```text
Logstag Agent: find new databases

Skipped cache: Redis and Valkey use numbered databases (0-15); add one with `logstag-agent configure`
Checking PostgreSQL db01.example.internal:5432 ...
  new: billing, reports
Checking MongoDB db02.example.internal:27017 ...
  no new databases

Found 2 new database(s).
Which ones should the agent monitor?: All of them

Checking that the saved login can connect to each of them ...
  billing: connects
  reports: cannot connect (...). Skipped: give the login access to it, then run `logstag-agent discover` again.

New targets:
  - db01_example_internal_billing: billing on db01.example.internal:5432
Save them to /etc/logstag-agent.toml? yes
Saved 1 new target(s). A copy of the old settings file is at /etc/logstag-agent.toml.20261202-154530.bak
Restart the agent service now, so it starts monitoring them? yes
Restarting the agent service ...
Agent service restarted.
```

You can run the command again at any time. It does not offer a database that a target already monitors.

## Oracle

A login inside a pluggable database (PDB) sees only that PDB. To list the other PDBs of the container database (CDB), the command needs a login to the CDB root:

- If a saved target logs in to the CDB root and can see the PDBs, the command uses it.
- Otherwise it asks for one: the CDB root service name (default: the name of the CDB), a username (default `SYSTEM`), and a password. It uses this login only for the list and never saves it.

The root login must be `SYSTEM`, or a common user that can see the PDBs. A common user sees no PDBs until a DBA runs this as SYS in the CDB root:

```sql
ALTER USER C##LOGSTAG SET CONTAINER_DATA=ALL CONTAINER=CURRENT;
```

A new PDB target uses the login of an existing PDB target and the default service name of the PDB: the PDB name, plus `.<db_domain>` when the database has a domain. Create the monitoring user in each new PDB first, or use a common user, as described on the [Oracle](../engines/oracle.md) page. Otherwise the command skips the PDB and says so.

The command lists a PDB that is not open (for example `MOUNTED`) with a note. Open it, then run the command again.

A standalone Oracle database (not a CDB) has no PDBs, so there is nothing to find.

## What the Command Does Not Do

| Case | What to do |
| --- | --- |
| Redis and Valkey | Their databases are numbered 0 to 15 and always exist. Add one with `logstag-agent configure` or by hand. |
| AWS RDS and Huawei Cloud RDS targets | Not supported. Add the database with `logstag-agent configure` or by hand. See [Managed Targets](../managed-targets.md). |
| A new database server | The command only looks at servers that a target already monitors. Add a new server with `logstag-agent configure`. |
| Dropped or renamed databases | The command never removes or changes targets. Remove the old target from the configuration file and restart the agent. |
| SQL Server with a case-sensitive server collation | Two databases whose names differ only in case (`Sales` and `sales`) count as one, so the second one is not offered. Add it by hand. |
| Two servers behind one shared address, such as a cloud gateway | Both servers count as one, so the command lists the databases of only one of them. Add targets for the other server by hand. |
| One Oracle CDB reached through two addresses, such as a RAC SCAN name and a node address | The command checks each address on its own, so a PDB monitored through one address can be listed as new under the other. Check the list before you save. |
| An Oracle CDB whose targets all log in to the CDB root | The command lists its PDBs but does not offer them. In Logstag, the first PDB target would take over the root target's database and its history. Contact Logstag support before you add PDB targets to this agent. |

## Undo a Run

Put the copy back and restart the agent.

Linux:

```bash
sudo cp /etc/logstag-agent.toml.<date-time>.bak /etc/logstag-agent.toml
sudo systemctl restart logstag-agent
```

Windows:

```powershell
Copy-Item "C:\ProgramData\Logstag Agent\logstag-agent.toml.<date-time>.bak" "C:\ProgramData\Logstag Agent\logstag-agent.toml"
Restart-Service "Logstag Agent"
```

## Messages

| Message | Meaning and fix |
| --- | --- |
| `could not list its databases: ...` | No saved login of that server could list its databases. Check that the server is up and reachable from the agent host, then check the login. The command still checks the other servers. |
| `cannot connect (...). Skipped: give the login access to it` | The monitoring login cannot connect to the new database. Give it access, then run the command again. |
| `the login cannot read it. Skipped` | MongoDB: the login connects but cannot read the database. Give it the read role on that database. |
| `cannot connect (...). Skipped: create the monitoring user in this PDB` | Oracle: the monitoring user does not exist in the new PDB. Create it, or use a common user. |
| `this login is in PDB ..., not in the CDB root` | Oracle: the service name you entered belongs to a PDB. Enter the CDB root service name. |
| `the login sees no PDBs` | Oracle: use `SYSTEM`, or run the `ALTER USER` command above. |
| `could not connect to service ... as ...` | Oracle: the root service name, username, or password is wrong. |
| `not open (MOUNTED)` | Oracle: open the PDB, then run the command again. |
| `a standalone database (not a CDB)` | Oracle: there are no PDBs to find on that server. |
| `every target logs in to the CDB root, so its PDBs ... are not offered` | Oracle: see [What the Command Does Not Do](#what-the-command-does-not-do). |
