# stevedore

Stateless file virtualization gateway.

## What it does

stevedore presents a single SMB/NFS namespace over storage that already exists somewhere else: sftp servers, http endpoints, object stores, local disk. Clients see one stable tree; behind each branch a translation layer speaks the backend's native protocol, per operation, live.

There is no migration, no assimilation, no metadata database that becomes the new source of truth. The backend stays authoritative. If someone moves a terabyte on the far side, stevedore is not lied to, because stevedore never believed anything: every readdir asks the backend.

## Why

Institutions accumulate disjoint storage: HPC clusters, cloud VMs, department NAS boxes, that one server under a desk. Nobody knows what exists or where. Commercial file virtualization solves this by taking ownership of your namespace for six figures. The open-source answer to "give everyone one familiar path to everything" did not exist.

## What it is not

- Not a cache or a performance layer. Translation speed caps at backend speed plus one round trip. Bulk I/O belongs on the fabric built for it.
- Not a sync tool. Nothing is copied.
- Not a metadata owner. Namespaces are computed, not stored.

## Architecture

A standalone daemon holds pluggable backend drivers behind one internal interface (open, read, write, readdir, stat). Protocol frontends are thin shims: a Samba VFS module and an NFS-Ganesha FSAL forwarding ops over a local socket. Identity is carried per-user end to end where the backend supports it (Kerberos/GSSAPI).

## Status

Design phase. Nothing works yet.
