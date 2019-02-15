Welcome to the create-audio-on-the-fly-attach-to-contentful wiki!

Expects request of the format
`{
  "name": "RandomGreeting-4",
  "entityId": "2ygQ4T6i5nQ2XDVfHNQzV4",
  "spaceId": "xx",
  "enviornment": "master or the one you want",
  "contentType": "will vary and you will have your own name here",
  "oldAssetId": "xx",
  "copyText": "The text to convert"
}`

Configuration neeeded at Contentful to create this request format is as below and will vary based upon your content model
`{
  "name": "{/payload/fields/name/en-US}",
  "entityId": "{ /payload/sys/id }",
  "spaceId": "{ /payload/sys/space/sys/id }",
  "enviornment": "{ /payload/sys/environment/sys/id }",
  "contentType": "{ /payload/sys/contentType/sys/id }",
  "oldAssetId": "{/payload/fields/audioFile/en-US/sys/id}",
  "copyText": "{/payload/fields/copyText/en-US}"
}`