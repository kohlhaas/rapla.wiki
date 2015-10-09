Some hints to get started in 2.0

Extension Points

look for the extension points in

- org.rapla.client.extensionpoints
- org.rapla.server.extensionpoints

you don't need a plugin class anymore to implement an extension. Just add the extension annotiation to your extension class that implements the extension interface.

Exmaple:

in org.rapla.server.servletpages.RaplaStatusPageGenerator

<pre>
@Extension(provides = RaplaPageExtension.class,id="server")
public class RaplaStatusPageGenerator implements RaplaPageExtension {
    RaplaResources m_i18n;
    @Inject
    public RaplaStatusPageGenerator(RaplaResources i18n) throws RaplaContextException {
        m_i18n = i18n;
    }

    public void generatePage( ServletContext context, HttpServletRequest request, HttpServletResponse response ) throws IOException {
       ... Page generation code here
    }
}
</pre>

adds a page that is available under http://localhost:8051/rapla?page=server

in org.rapla.server.internal.RaplaStatusEntry

<pre>
@Extension(provides = HtmlMainMenu.class,id="status")
public class RaplaStatusEntry extends DefaultHTMLMenuEntry implements HtmlMainMenu
{
    @Inject
    public RaplaStatusEntry(RaplaResources i18n)
    {
        super(i18n.getString("server_status"), "rapla?page=server");
    }
}
</pre>

adds a link on the main page


Internationalization
===============

2.0 doesn't use xmls
