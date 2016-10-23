ConfigSections:
Hace referencia a todos los sub items dentro del web config. En otras palabras son items customizados los cuales pueden accederse dependiendo de la ruta.

Código para declarar un nuevo section:

    <configSections>
      <sectionGroup name="ecommerce">
        <section name="core" type="TFI.GUI.CORE.Helpers.ConfigSection" allowLocation="true" allowDefinition="Everywhere" />
      </sectionGroup>
    </configSections>

+ **type**: ruta en donde se genera la clase de ConfigSection, la cual declara como acceder.

Declaración de datos dentro del Web.Config:

    <ecommerce>
      <core>
        <site cuit="123456" />
      </core>
    </ecommerce>

Definicion ConfigSection:

    using System.Configuration;
    using System.Runtime.Serialization;

    namespace TFI.CORE.Helpers
    {
      [DataContract()]
      public class ConfigSection : ConfigurationSection
      {
          [IgnoreDataMember()]
          public static ConfigSection Default
          {
              get { return (ConfigSection)ConfigurationManager.GetSection("ecommerce/core"); }
          }

          [ConfigurationProperty("site")]
          public SiteConfigurationElement Site
          {
              get { return (SiteConfigurationElement)this["site"]; }
              set { this["site"] = value; }
          }

          [DataContract()]
          public class SiteConfigurationElement : ConfigurationElement
          {
              [DataMember()]
              [ConfigurationProperty("cuit", IsRequired = true)]
              public string Cuit
              {
                  get { return (string)this["cuit"]; }
                  set { this["cuit"] = value; }
              }
          }
       }
    }


### **Modo de acceso**:
var valor = ConfingSection.Default.Site.Cuit; -> obtendriamos un valor string, esto viene casteado desde el ConfigSection.

