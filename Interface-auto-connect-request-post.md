## Maintenance
[The `store` topic category in the Snapcraft Forum](https://forum.snapcraft.io/c/store)

## Interface auto-connect request for the `nano-strict` snap
Dear @reviewers, I would like to request the following interface auto-connections for <https://snapcraft.io/nano-strict> according to the [process for aliases, auto-connections and tracks](https://forum.snapcraft.io/t/process-for-aliases-auto-connections-and-tracks/455).

| Interface Name | Reasoning |
| :-: | :-: |
| `personal-files`<br>Read-write access<br>`$HOME/.config/nano`<br>`$HOME/.nanorc` | The upstream preferred location of user-wide rcfiles([source](http://git.savannah.gnu.org/cgit/nano.git/tree/src/rcfile.c#n1231)), and is commonly edited manually using itself. |
| `system-files`<br>Read-only access<br>`/etc/nanorc` | The upstream preferred location of system-wide rcfiles([source](http://git.savannah.gnu.org/cgit/nano.git/tree/src/rcfile.c#n1231)), assuming that users can always override the system-wide settings in the user-wide rcfiles read-write access is not requested at the moment |

---

Thanks in advance!
