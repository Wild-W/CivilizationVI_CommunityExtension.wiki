# Objects

# Plot

## Instanced Members
> 🗣️ **Notice**\
> Instanced methods should be indexed with `:` when called.

### SetAppeal

#### Parameters
| Parameter | Type | Description |
| - | - | - |
| appeal | `integer` | Appeal to set the plot to. The game automatically adjusts this each turn. Use [Plot.LockAppeal](#LockAppeal) to prevent it from being adjusted further. |

### LockAppeal

#### Parameters
| Parameter | Type | Description |
| - | - | - |
| toLock | `boolean` | `true` to lock the appeal, `false` to unlock it. This will not prevent direct memory manipulation. |