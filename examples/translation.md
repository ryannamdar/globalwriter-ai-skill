# Example: Natural translation

## Request

Translate the following into German for Germany. Keep it friendly, clear, and professional. Preserve the placeholder exactly.

Source:

"Hi {{first_name}}, your order has shipped. You can track it using the link below. Thanks for shopping with us!"

## Expected approach

- Use natural German rather than a word-for-word rendering.
- Keep `{{first_name}}` unchanged.
- Preserve the shipping status and tracking instruction.
- Use a friendly customer-service tone.

## Example output

Hallo {{first_name}}, deine Bestellung wurde versendet. Über den folgenden Link kannst du sie verfolgen. Vielen Dank für deinen Einkauf!

## Quality notes

The informal "du" form is assumed. Use "Sie" instead if the brand's customer communication requires formal address.
