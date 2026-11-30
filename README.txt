Anastasia's flag football practice app
======================================

Two files matter: index.html and the clips folder. Keep them together --
the page looks for the videos at clips/<play>.mp4, right next to itself.

Nothing else is needed. No server, no database, no internet connection for
anything except loading the page itself.

TO PUT IT ONLINE (pick one)

  Netlify Drop ...... https://app.netlify.com/drop
                      Drag this whole folder onto the page. You get a link
                      in about 20 seconds. No account needed to start.

  Cloudflare Pages .. Create a project, choose "Direct Upload", drag the
                      folder. Free.

  Vercel ............ vercel.com -> Add New -> Project -> upload the folder.

  Your own site ..... Upload the folder by FTP or your host's file manager.
                      Put it somewhere like /plays/ and the address becomes
                      yoursite.com/plays/

TO JUST OPEN IT ON A COMPUTER

  Double-click index.html. Everything works except the videos, which some
  browsers refuse to play from a plain file:// path. Hosting it fixes that.
