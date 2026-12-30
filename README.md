# Creating a Linux Admin Group Across Application Servers

## Objective

Implement group-based access control for xFusionCorp Industries by creating the `nautilus_admin_users` group on all three application servers in the Stratos Datacenter and adding user `stark` to the group.

## Environment

- Application servers: all three application servers in the Stratos Datacenter
- Access: SSH from the jump host
- Group: `nautilus_admin_users`
- User: `stark`

## Implementation

Connect to each application server from the jump host via SSH.

On each application server, create the group, create the user if required, and add the user to the group:

```bash
sudo groupadd -f nautilus_admin_users
id stark || sudo useradd -m stark
sudo usermod -aG nautilus_admin_users stark
```

### Screenshots

Creating the group and adding the user on the first application server:

![Creating the group and adding the user on the first application server](images/01-create-group-and-add-user.png)

Creating the group and adding the user on the second application server:

![Creating the group and adding the user on the second application server](images/02-create-group-and-add-user.png)

Creating the group and adding the user on the third application server:

![Creating the group and adding the user on the third application server](images/03-create-group-and-add-user.png)

## Validation

Verify the group membership on each application server:

```bash
getent group nautilus_admin_users
id stark
```

The group exists on all three application servers, and `stark` is a member of `nautilus_admin_users` on all three application servers.

## Skills Demonstrated

- Linux user and group administration
- Group-based access control
- SSH access through a jump host
- Account verification with `id` and `getent`
