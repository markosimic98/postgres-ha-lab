# PostgreSQL HA Lab (Patroni + etcd + VIP + HAProxy + PgBouncer)

This lab creates a 3-node PostgreSQL HA cluster using Vagrant (VirtualBox) and
Ansible. It includes:

- 3 PostgreSQL nodes managed by Patroni
- etcd consensus (3 nodes)
- Keepalived VIP
- HAProxy for primary/replica routing
- PgBouncer connection pooling
- watchdog service

## Topology

| Node | IP              | Roles |
| ---- | --------------- | ----- |
| db1  | 192.168.56.11   | etcd, patroni, postgres, keepalived, haproxy, pgbouncer |
| db2  | 192.168.56.12   | etcd, patroni, postgres, keepalived, haproxy, pgbouncer |
| db3  | 192.168.56.13   | etcd, patroni, postgres, keepalived, haproxy, pgbouncer |
| VIP  | 192.168.56.100  | Keepalived floating IP |

## Prerequisites

- VirtualBox
- Vagrant
- Ansible (on the host running `vagrant`)

## Quick start

```bash
vagrant up
```

## Testing

After `vagrant up` completes:

```bash
psql "host=192.168.56.100 port=6432 user=app dbname=app"
```

If you do not have `psql` on the host:

```bash
sudo apt install postgresql-client
```

Validate the cluster services and VIP:

```bash
ansible-playbook playbooks/validate.yml
```

HAProxy endpoints:

- Primary: `192.168.56.100:5000`
- Replicas: `192.168.56.100:5001`
- HAProxy stats: `http://192.168.56.100:7000`

Patroni REST API:

- `http://192.168.56.11:8008`
- `http://192.168.56.12:8008`
- `http://192.168.56.13:8008`

## Notes

- This lab uses PostgreSQL from the PGDG repository.
- Patroni controls the PostgreSQL service; the native `postgresql` service is
  disabled.
