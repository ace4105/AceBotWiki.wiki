# Syntax
In the following pages, an argument wrapped in < > is **required** while and argument wrapped in [ ] is **optional**.

# Role Management

## !addrole

**Who can use the command?**

Everyone.

**What does it do?**

The _**!addrole**_ command allows server members to add roles from a list of roles indicated
by the server owner as addable.

**Arguments**

If provided no argument, the bot will provide a list of addable roles.
To add a role use the command with the index of the role you wish to add as the only argument.

## !removerole
**Who can use the command?**

Everyone.

**What does it do?**

The _**!removerole**_ command allows server members to remove roles from a list of roles indicated
by the server owner as addable.

**Arguments**

If provided no argument, the bot will provide a list of addable roles.
To remove a role use the command with the index of the role you wish to remove as the only argument.

## !makeroleaddable

**Who can use the command?**

Only the server owner.

**What does it do?**

The _**!makeroleaddable**_ command allows the server owner to set a role as an addable roles.
Addable roles can be added and removed by server members using the _**!addrole**_ command.

**Arguments**

A list of roles to make addable. The roles could be the role name (which must be wrapped in quotations if more than one word), the role ID number, or a mention of the role.

## !makerolenotaddable

**Who can use the command?**

Only the server owner.

**What does it do?**

The _**!makerolenotaddable**_ command allows the server owner to remove a role from the list of addable roles.
Addable roles can be added and removed by server members using the _**!addrole**_ command.

**Arguments**

A list of roles to remove from the list of addable roles. The roles could be the role name (which must be wrapped in quotations if more than one word), the role ID number, or a mention of the role.

# RNG Based Commands

## !flipcoin
**Example**
`!flipcoin [N]`
