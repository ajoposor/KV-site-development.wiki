Godaddy, Contact Form 7, Gmail (company), Postman SMTP

1.- Able to setup Postman SMTP as suggested by:
case CPanel on Linux, smpt: localhost, port 25, authentications void.

2. Also able to set up Postman to work with Gmail Api, on Godaddy shared host. Set api credentials.

3. Contact Form 7 didn't work.
   * Found that it didn't work when sending mail to domain.

   * It did work sending mail to other domains, even setting Reply-To: customer-email

   * Issue was at gmail. You have to set alias as an alternative sending mail, in order to have mails send from main account name to alias to appear on inbox


Last working settings (using Godaddy smtp localhost 25), option 1: Postman working settings using dodaddy mail server localhost on port 25 no username or password

[[https://rawgit.com/ajoposor/KV-site-development/master/img/Postmant%20on%20Godaddy%20%201%20-%20Account.png|alt=Postman 1 - Account]]

[[https://rawgit.com/ajoposor/KV-site-development/master/img/Postmant%20on%20Godaddy%20%202%20-%20Message.png|alt=Postman 2 - Message]]

[[https://rawgit.com/ajoposor/KV-site-development/master/img/Postmant%20on%20Godaddy%20%203%20-%20Logging.png|alt=Postman 3 - Logging]]

[[https://rawgit.com/ajoposor/KV-site-development/master/img/Postmant%20on%20Godaddy%20%204%20-%20Advanced.png|alt=Postman 4 - Advanced]]



option 2, using gmail api.

On postman, using gmail api, 
   * Account / transport  / type Gmail API, Authentication, get client ID and Client secret from google api de kapital value

   * Message, email address: info@kapitalvalue.com, name: kapitalvalue Contact Form, Reply-To: info@kapitalvalue.com


On Contact Form 7: 

[[https://rawgit.com/ajoposor/KV-site-development/master/img/Contact Form 7 1 Mail.png|alt=Postman 4 - Advanced]]



