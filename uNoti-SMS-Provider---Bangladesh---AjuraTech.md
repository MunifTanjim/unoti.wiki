# uNoti SMS Provider - AjuraTech

Homepage: https://www.ajuratech.com/

## Implementation

```ts
import fetch from 'node-fetch'
import qs from 'qs'

type NotiProvider<T> = import('unoti').NotiProvider<T>

type SMSParams = {
  to: string
  text: string
}

type AjuraTechResponse = {
  ErrorCode:
    | '000'
    | '001'
    | '003'
    | '004'
    | '005'
    | '006'
    | '007'
    | '008'
    | '009'
    | '010'
    | '011'
    | '012'
    | '013'
    | '014'
    | '015'
    | '017'
    | '018'
    | '019'
    | '020'
    | '021'
    | '022'
    | '023'
    | '024'
    | '025'
    | '026'
    | '027'
  ErrorMessage:
    | 'Done'
    | 'login details cannot be blank'
    | 'sender cannot be blank'
    | 'message text cannot be blank'
    | 'message data cannot be blank'
    | 'error: generic error description'
    | 'username or password is invalid'
    | 'account not active'
    | 'account locked, contact your account manager'
    | 'api restriction'
    | 'ip address restriction'
    | 'invalid length of message text'
    | 'mobile numbers not valid'
    | 'account locked due to spam message contact support'
    | 'senderid not valid'
    | 'groupid not valid'
    | 'multi message to group is not supported'
    | 'schedule date is not valid'
    | 'message or mobile number cannot be blank'
    | 'insufficient credits'
    | 'invalid jobid'
    | 'parameter missing'
    | 'invalid template or template mismatch'
    | '{Field} can not be blank or empty'
    | 'invalid date range'
    | 'invalid optin user'
    | string
  JobId: string
  MessageData: Array<{
    Number: string
    MessageId: string
  }>
}

type AjuraTechAuthParams =
  | { user: string; password: string }
  | { APIKey: string }

type AjuraTechQueryParams = AjuraTechAuthParams & {
  senderid: string
  channel: 'Normal' | string
  DCS: 0 | 8
  flashsms: 0 | 1
  number: string
  text: string
  schedtime?: string
  groupid?: string
}

const nonAsciiRegex = /[^\u0000-\u007F]/

function includesNonAsciiCharacter(string: string): boolean {
  return nonAsciiRegex.test(string)
}

export const getAjuratechSMSProvider = ({
  id = 'ajuratech',
  apiUrl = 'http://sms.ajuratech.com/api/mt/SendSMS',
  user,
  password,
  from,
}: {
  id?: string
  apiUrl?: string
  user: string
  password: string
  from: string
}): NotiProvider<SMSParams> => {
  const ajuratechSMSProvider: NotiProvider<SMSParams> = {
    id,
    send: async (request) => {
      const { to, text } = request

      const hasNonAsciiText = includesNonAsciiCharacter(text)

      const queryParams: AjuraTechQueryParams = {
        user,
        password,
        senderid: from,
        channel: 'Normal',
        DCS: hasNonAsciiText ? 8 : 0,
        flashsms: 0,
        number: to,
        text,
      }

      const response = await fetch(`${apiUrl}?${qs.stringify(queryParams)}`)

      const data: AjuraTechResponse = await response.json()

      if (data.ErrorCode !== '000') {
        throw new Error(
          `AjuraTech SMS Failure: ${JSON.stringify({
            ErrorCode: data.ErrorCode,
            ErrorMessage: data.ErrorMessage,
          })}`
        )
      }

      const id = data.MessageData.length ? data.MessageData[0].MessageId : ''

      return {
        id,
      }
    },
  }

  return ajuratechSMSProvider
}
```

## Usage

```ts
const ajuratech = getAjuratechSMSProvider({
  user: 'unoti',
  password: 'password',
  from: 'UNOTI',
});

ajuratech.send({
  to: '8801711111111',
  text: 'Hello World!'
})
```