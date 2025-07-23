Installing Processwire with DeWired is as simple as running:

```bash
ddev dw-install
```

But let me share some tips and guide you from zero, to see if I can convince you to use DeWired as your go-to way to kick off any Processwire project.

# Installing from Zero

## TL;DR

```bash
mkdir myproject
cd myproject
ddev config --auto
ddev add-on get lemachinarbo/ddev-dewired
ddev dw-install
```

## Step by Step

>[!important]
> This guide assumes you're using DDEV for local development. Aren’t you? It's time to [convert](https://ddev.com/get-started/).

## DDEV setup

Hands on the keyboard! Open your terminal and start by creating a DDEV project:

```bash
mkdir myproject
cd myproject
ddev config --auto
```

By using [--auto](https://ddev.readthedocs.io/en/stable/users/usage/commands/#config), we're just accepting the defaults, which makes the kick-off faster and sets up an almost ready-to-go DDEV container, where we can install the DeWired add-on. To install it, type:

```bash
ddev add-on get lemachinarbo/ddev-dewired
```

And that's all you need to make the DeWired commands available in your DDEV project.

# Customizing your installation