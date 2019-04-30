Welcome to the UrbanDictionnet wiki! (lel auto generated message)

To first use this library, you should create an instance of `UrbanClient`.

```cs
var client = new UrbanClient();
```

Want to find a definiton? Use the `GetWordAsync()` function! It' easy.

```cs
// Where client is an UrbanClient
var myDefiniton = await client.GetWordAsync("kek");
```