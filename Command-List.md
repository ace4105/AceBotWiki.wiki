# Syntax
In the following pages, an argument wrapped in < > is **required** while an argument wrapped in [ ] is **optional**.

# Role Management

## !addrole
**Usage** `!addrole [i]`

The optional argument `i` is the index corresponding to the role you wish to add.
If the command is used without an argument, the list of addable roles will be returned.

**Who can use the command?**

Everyone.

**What does it do?**

The _**!addrole**_ command allows server members to add roles from a list of roles indicated
by the server owner as addable.

## !removerole
**Usage** `!removerole [i]`

The optional argument `i` is the index corresponding to the role you wish to remove.
If the command is used without an argument, the list of removeable roles will be returned.

**Who can use the command?**

Everyone.

**What does it do?**

The _**!removerole**_ command allows server members to remove roles from a list of roles indicated
by the server owner as addable.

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

**Usage**`!flipcoin [N]`
