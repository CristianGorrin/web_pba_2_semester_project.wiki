# General ideas

Thoughts on how to design the app.

## Check-in

<table>
  <tr>
    <td></td>
    <td>Pros</td>
    <td>Cons</td>
  </tr>
  <tr>
    <td>
      Automatic WiFi recognition
    </td>
    <td>
      <ul>
        <li>
          Connect to school WiFi once
        </li>
        <li>
          Check-in happens automatically once the phone connects
        </li>
      </ul>
    </td>
    <td>
      <ul>
        <li>
          WiFi connection required
        </li>
        <li>
          Can easily be spoofed
        </li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>
      Static QR code
    </td>
    <td>
      <ul>
        <li>
          Can be put on stickers/posters
        </li>
      </ul>
    </td>
    <td>
      <ul>
        <li>
          QR code can be photographed and reused
        </li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>
      Dynamic/disposable QR code
    </td>
    <td>
      <ul>
        <li>
          Can be generated using date, time and hashes
        </li>
        <li>
          Always unique
        </li>
        <li>
          Can be changed periodically, down to once every 30 seconds
        </li>
      </ul>
    </td>
    <td>
      <ul>
        <li>
          Must be displayed on a screen
        </li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>
      NFC chips
    </td>
    <td>
      <ul>
        <li></li>
      </ul>
    </td>
    <td>
      <ul>
        <li>
          Can not be utilized on iOS devices
        </li>
      </ul>
    </td>
  </tr>
</table>