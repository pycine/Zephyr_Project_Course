what is west


![[Pasted image 20260615103457.png]]

![[Pasted image 20260615103506.png]]
![[Pasted image 20260615103524.png]]

`west.yml` is the **manifest file** used by **West** — the meta-tool that manages Zephyr RTOS workspaces. It tells West which Git repositories to clone, where to put them, and which versions (commits/tags/branches) to check out.

### What it does

Think of `west.yml` as a dependency and workspace configuration file. When you run `west init` and `west update`, West reads this file to:

1. **Clone repositories** (called "projects") — not just Zephyr itself, but also HALs, libraries, tools, and modules.
    
2. **Place them at specific paths** in your workspace.
    
3. **Check out exact revisions** (SHA, tag, or branch) for reproducible builds.
    
4. **Import other manifests** recursively — Zephyr's own `west.yml` imports dozens of modules (CMSIS, HALs, etc.), so your application manifest can pull all of those in automatically.

![[Pasted image 20260722175505.png]]
### Creating workspace