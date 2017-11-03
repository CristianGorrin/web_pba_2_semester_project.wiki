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
      Geolocation
    </td>
    <td>
      <ul>
        <li>
          Can be automatic
        </li>
      </ul>
    </td>
    <td>
      <ul>
        <li>
          Can easily be spoofed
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
        <li>
          Requires physical presence
        </li>
        <li>
          Student can use door chip
        </li>
      </ul>
    </td>
    <td>
      <ul>
        <li>
          Can not be utilized on iOS devices
        </li>
        <li>
          Teacher must have access to Android device
        </li>
      </ul>
    </td>
  </tr>
</table>

## Values
<table>
  <tr>
    <td>
      Value
    </td>
    <td>
      Definition / format
    </td>
  </tr>
  <tr>
    <td>
      Class UUID
    </td>
    <td>
      /^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i
    </td>
  </tr>
  <tr>
    <td>
      Class Datetime
    </td>
    <td>
      Y-m-d H:i
    </td>
  </tr>
  <tr>
    <td>
      Server Secret
    </td>
    <td>
      /^[a-zA-Z0-9]{256}$/i
    </td>
  </tr>
  <tr>
    <td>
      Server Secret (SHA-1 hash)
    </td>
    <td>
      sha1(class-uuid:class-datetime:server-secret) /^[0-9a-f]{40}$/i
    </td>
  </tr>
  <tr>
    <td>
      App Secret
    </td>
    <td>
      /^[a-zA-Z0-9]{256}$/i
    </td>
  </tr>
  <tr>
    <td>
      App Secret (SHA-1 hash)
    </td>
    <td>
      sha1(class-uuid:class-datetime:student-uuid:latitude:longitude:app-secret) /^[0-9a-f]{40}$/i
    </td>
  </tr>
  <tr>
    <td>
      QR Code
    </td>
    <td>
      class-uuid:class-datetime:server-secret-hash
    </td>
  </tr>
  <tr>
    <td>
      Coordinates: Longitude
    </td>
    <td>
      ^\-?(((180)|1[0-7][0-9])|[0-9]{1,2})(\.[0-9]{1,6})?$
    </td>
  </tr>
  <tr>
    <td>
      Coordinates: Latitude
    </td>
    <td>
      ^\-?(90|[1-8]?[0-9])(\.[0-9]{1,6})?$
    </td>
  </tr>
</table>

### QR code
- Class UUID
- Hashed server secret
- Class date

### Hashed server secret
- Class UUID
- Class date
- Server secret

### Hashed app secret
- Class UUID
- Class date
- App secret

### App to server
- Student device UUID
- Class UUID
- Class date
- Hashed server secret
- Hashed app secret
- Latitude
- Longitude
- Image