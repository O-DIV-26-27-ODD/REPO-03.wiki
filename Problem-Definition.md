<h1>Need statement : Smart Chess Bot</h1>
<h2>Table 1.1 – Question and Answers</h2>

<table>
  <thead>
    <tr>
      <th>No.</th>
      <th>Questions</th>
      <th>Answers</th>
      <th>Objective</th>
      <th>Function</th>
      <th>Constraint</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>What is the budget?</td><td>Under ₹10,000</td><td></td><td></td><td>✓</td></tr>
    <tr><td>2</td><td>Size required</td><td>1.5 × 1.5 ft</td><td></td><td></td><td>✓</td></tr>
    <tr><td>3</td><td>Material of the chess board and chess pieces</td><td>Acrylic sheets or PLA or resin</td><td></td><td></td><td>✓</td></tr>
    <tr><td>4</td><td>What colour is the chess board?</td><td>Black and white</td><td></td><td></td><td>✓</td></tr>
    <tr><td>5</td><td>What levels are required on the chess board?</td><td>Casual, Rapid, Blitz</td><td></td><td>✓</td><td></td></tr>
    <tr><td>6</td><td>Warning and checkmate indicators</td><td>Beep sound</td><td></td><td>✓</td><td>✓</td></tr>
    <tr><td>7</td><td>Main component used to link chess board and app</td><td>ESP32</td><td></td><td>✓</td><td>✓</td></tr>
    <tr><td>8</td><td>Movement of chess pieces</td><td>Magnets and stepper motor</td><td></td><td>✓</td><td></td></tr>
    <tr><td>9</td><td>Do you want a pause/resume button?</td><td>Yes</td><td></td><td>✓</td><td></td></tr>
    <tr><td>10</td><td>Can we update the software later?</td><td>Yes</td><td></td><td>✓</td><td></td></tr>
    <tr><td>11</td><td>Are the components replaceable easily by the user?</td><td>Each component can be replaced separately if it fails</td><td>✓</td><td></td><td></td></tr>
    <tr><td>12</td><td>How durable is it?</td><td>One-year warranty is provided</td><td></td><td></td><td>✓</td></tr>
    <tr><td>13</td><td>Can the bot be used in offline mode?</td><td>No, it needs Wi-Fi/Bluetooth</td><td></td><td></td><td>✓</td></tr>
    <tr><td>14</td><td>For how long can it run during a game?</td><td>60 minutes</td><td></td><td></td><td>✓</td></tr>
    <tr><td>15</td><td>What is the expected life span for the chess bot?</td><td>3 years</td><td>✓</td><td></td><td></td></tr>
    <tr><td>16</td><td>How will the chess bot eliminate the piece of the player?</td><td>The eliminated piece will move automatically to its assigned position, or we can move it manually</td><td></td><td>✓</td><td></td></tr>
    <tr><td>17</td><td>Will the chess bot generate sound while moving the pieces?</td><td>Low; it can be reduced by controlling motor speed</td><td></td><td></td><td>✓</td></tr>
    <tr><td>18</td><td>Can the bot remember the game if the power goes off?</td><td>Yes, it stores the data of every game played</td><td>✓</td><td></td><td></td></tr>
    <tr><td>19</td><td>Can a player take a move back in case of an illegal move?</td><td>Yes</td><td></td><td>✓</td><td></td></tr>
    <tr><td>20</td><td>How much electricity will it consume?</td><td>5 Wh per game (60 minutes)</td><td></td><td></td><td>✓</td></tr>
  </tbody>
</table>
<h3>Table 1.2- Identifying Objectives</h3>
<table>
  <thead>
    <tr>
      <th>No.</th>
      <th>Objective</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>Chess bot should remember the game history</td>
    <tr><td>2</td><td>Components should be easily replacable</td>
    <tr><td>3</td><td>Lifespan of chess bot should be atleast 3 years</td>
    <tr><td>4</td><td>Smooth movement of chess pieces without collision</td>
    <tr><td>5</td><td>No time lag between player turns</td>
  </tbody>
</table>
<p>Problem Definition - 1.1 
   Design a Smart Chess Bot which should provide smooth movement of chess pieces without collisions and minimal time lag between player turns, whose components should be easily replaced if diagnosed with faults or damages, whose lifespan should be at least 3 years and should remember the game history.</p>
<h4>Table 1.4 - Identifying Constraints</h4>
<table>
  <thead>
    <tr>
      <th>No.</th>
      <th>Constraints</th>
    </tr>
  </thead>
  <tbody>
  <tr><td>1</td><td>Budget is under Rs.10,000</td>
  <tr><td>2</td><td>Size of chess bot model should be 1.5ft*1.5ft</td>
  <tr><td>3</td><td>Material of chess pieces should be acrylic or resin or plastic</td> 
  <tr><td>4</td><td>Colour of board should be black and white</td>
  <tr><td>5</td><td>Main component to be used - ESP32</td>
  <tr><td>6</td><td>One year warranty</td>
  <tr><td>7</td><td>Needs wifi/bluetooth/ethernet</td>
  <tr><td>8</td><td>Can run upto 60mins at a time</td>
  <tr><td>9</td><td>Lifespan is at least 3 years</td>
  <tr><td>10</td><td>Produces sound while movement of chess pieces</td>
  <tr><td>11</td><td>Consumes 5W power per game of 60mins</td>
  </tbody>
</table>
<p>Problem definition 1.2 - Design a Smart Chess Bot which should provide smooth movement of chess pieces without collisions and minimal time lag between player turns, whose components should be easily replaced if diagnosed with faults or damages, whose lifespan should be at least 3 years, should remember the game history and whose software should be updateable. The smart chess bot model dimensions should be 1.5ft*1.5ft, colour of board be black and white, material of pieces be acrylic or resin or plastic. Main component should be ESP32, 1 year warranty and 3 year lifespan at least.It can run only for an hour at a time consuming 5W per game, needs wifi or bluetooth or ethernet connection and produces sound while movement of chess pieces.</p>

<h5>Table 1.3 - Identifying Functions</h5>
<table>
  <thead>
    <tr>
      <th>No.</th>
      <th>Functions</th>
    </tr>
  </thead>
  <tbody>
  <tr><td>1</td><td>The game played on chess board should be displayed on the app</td>
    <tr><td>2</td><td>Indicators for checkmate and wrong moves</td>
    <tr><td>3</td><td>ESP32- main component to link chess board and app</td>
    <tr><td>4</td><td>Three levels of difficulty on the chess board</td>
    <tr><td>5</td><td>Movement of chess pieces by magnets and stepper motor</td>
    <tr><td>6</td><td>On/off,pause/resume buttons on the board</td>
    <tr><td>7</td><td>Software should be updateable </td>
    <tr><td>8</td><td>The eliminated chess pieces should move to their assigned places</td>
    <tr><td>9</td><td>Player should be able to take back his/her move in case of wrong move</td>
  </tbody>
</table>
<p>Problem definition 1.3 - Design a Smart Chess Bot which should provide smooth movement of chess pieces without collisions and minimal time lag between player turns, whose components should be easily replaced if diagnosed with faults or damages, whose lifespan should be at least 3 years, should remember the game history and whose software should be updateable.The smart chess bot model dimensions should be 1.5ft*1.5ft, colour of board be black and white, material of pieces be acrylic or resin or plastic. Main component should be ESP32, 1 year warranty and 3 year lifespan at least.It can run only for an hour at a time consuming 5W per game, needs wifi or bluetooth or ethernet connection and produces sound while movement of chess pieces. The smart chess bot should be linked to an app using ESP32 so that the game played on the board should also be displayed on the app. There should be a visual/sound indicator for checkmates and wrong moves, 3 levels of difficulties, On/off,Pause/resume buttons on the board. Movement of chess pieces should be using magnets and stepper motor and the eliminated pieces should move to their assigned places. The player should be able to take back their move incase of wrong moves.</p>

