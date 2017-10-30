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

## Values
class-uuid		/^[0-9A-F]{8}-[0-9A-F]{4}-4[0-9A-F]{3}-[89AB][0-9A-F]{3}-[0-9A-F]{12}$/i
class-datetime		Y-m-d H:i
server-secret		[\w\d]{256}
server-secret-hash	sha1(class-uuid:class-datetime:server-secret)
app-secret		[\w\d]{256}
app-secret-hash		sha1(class-uuid:class-datetime:student-uuid:latitude:longitude:app-secret)
qr-code			class-uuid:class-datetime:server-secret-hash

QR code:
- Class UUID
- Hashed server secret
- Class date

Hashed server secret:
- Class UUID
- Class date
- Server secret

Hashed app secret:
- Class UUID
- Class date
- App secret

App to server:
- Student device UUID
- Class UUID
- Class date
- Hashed server secret
- Hashed app secret
- Latitude
- Longitude
- Image