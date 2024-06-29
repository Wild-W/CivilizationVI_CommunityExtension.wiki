# DiplomaticRelations

## Static Members
> 🗣️ **Notice**\
> Static methods should be indexed with `.`

### ChangeGrievanceScore

#### Parameters
| Parameter | Type | Description |
| - | - | - |
| player1Id | `integer` | ID of the receiving player. |
| player2Id | `integer` | ID of the inflicting player. |
| amount | `integer` | Total score change, can be negative. |

# CityTradeManager

## Static Members
> 🗣️ **Notice**\
> Static methods should be indexed with `.`

### SetHasConstructedTradingPost

#### Parameters
| Parameter | Type | Description |
| - | - | - |
| city | `City` | City to build or remove trading post from. |
| playerId | `integer` | ID of the player with the trading post. |
| toConstruct | `boolean` | Whether it has been constructed. |

# CultureManager

## Static Members
> 🗣️ **Notice**\
> Static methods should be indexed with `.`

### FindOrAddGreatWork

#### Parameters
| Parameter | Type | Description |
| - | - | - |
| greatWorkIndex | `integer` | `Index` column from the `GreatWorks` database table. |

#### Returns
| Return | Type | Description |
| - | - | - |
| greatWorkListIndex | `integer` | Internal ID for great works that get created in-game. |
