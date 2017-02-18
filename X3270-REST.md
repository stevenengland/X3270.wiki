# Introduction
# Sample Implementation
## Create the API Client
The heart of X3270.Rest is an API client. x3270 offers three different choices to access the REST interface:
* Text - Offers basic access to the terminal mask.
* Status Text - Offers the same as Text with an additional output of the status line.
* JSON - Not implemented yet.
Because Text is the same as Status Text with less information and JSON is not yet implemented, only the Status Text interface was wrapped so far. To use it just create a corresponding Status Text API Client like so:
```csharp
private readonly StatusTextApiClient apiClient = new StatusTextApiClient("http://localhost", 6001);
``` 
This line assumes that you have a running x3270 terminal that was started with -httpd switch on Port 6001:
```bash
wc3270 -httpd 6001 +S -utf8 "test.wc3270"
```
In this example UTF8 was turned on and a session with the name test was used.
Once you brought up the API client you can remote control the x3270 client with ease:
```csharp
// Check the connection status first
var response = await this.apiClient.CheckConnectionStatus().ConfigureAwait(false);
if (response.ErrorText != string.Empty)
   throw new Exception("Ups, something went terribly wrong!");
// Get the screen in ASCII representation
var ascii = this.apiClient.Ascii().ConfigureAwait(false);
// Check the content
if (ascii.PayLoad.ToAsciiMatrix()[15][10] == "u")
{
   // Press "Enter"
   this.apiClient.Enter().ConfigureAwait(false);
}
```