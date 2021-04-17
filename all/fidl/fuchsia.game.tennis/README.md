[TOC]

# fuchsia.game.tennis


## **PROTOCOLS**

## Paddle {#Paddle}
*Defined in [fuchsia.game.tennis/tennis.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.game.tennis/tennis.fidl;l=26)*


### Down {#fuchsia.game.tennis/Paddle.Down}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### NewGame {#fuchsia.game.tennis/Paddle.NewGame}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>is_player_2</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>



### Stop {#fuchsia.game.tennis/Paddle.Stop}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

### Up {#fuchsia.game.tennis/Paddle.Up}




#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## TennisService {#TennisService}
*Defined in [fuchsia.game.tennis/tennis.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.game.tennis/tennis.fidl;l=8)*


### GetState {#fuchsia.game.tennis/TennisService.GetState}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#GameState'>GameState</a></code>
            </td>
        </tr></table>

### RegisterPaddle {#fuchsia.game.tennis/TennisService.RegisterPaddle}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>player_name</code></td>
            <td>
                <code>string</code>
            </td>
        </tr><tr>
            <td><code>paddle</code></td>
            <td>
                <code><a class='link' href='#Paddle'>Paddle</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### GameState {#GameState}
*Defined in [fuchsia.game.tennis/tennis.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.game.tennis/tennis.fidl;l=13)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="GameState.ballX">
            <td><code>ballX</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="GameState.ballY">
            <td><code>ballY</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="GameState.player_1_y">
            <td><code>player_1_y</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="GameState.player_2_y">
            <td><code>player_2_y</code></td>
            <td>
                <code>float64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="GameState.player_1_score">
            <td><code>player_1_score</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="GameState.player_2_score">
            <td><code>player_2_score</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="GameState.time">
            <td><code>time</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="GameState.game_num">
            <td><code>game_num</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="GameState.player_1_name">
            <td><code>player_1_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="GameState.player_2_name">
            <td><code>player_2_name</code></td>
            <td>
                <code>string</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>













