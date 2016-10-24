Agregar el archivo Web.ConnectionStrings.config con el siguiente código:

    <connectionStrings>
      <add name="DataContext" 
       connectionString="Data Source=(local);Initial Catalog=ECommerce;User Id=sa;Password=1234"            
       providerName="System.Data.SqlClient" />
    </connectionStrings>



Dentro del web.config agregar el tag, para hacer referencia a este nuevo archivo:

    <connectionStrings configSource="Web.ConnectionStrings.config" />

Editar el .csproj para que el tag de el archivo nuevo "Web.ConnectionStrings.config" quede asi:

    <None Include="Web.ConnectionStrings.config">
      <DependentUpon>Web.config</DependentUpon>
    </None>

   <connectionStrings>
     <add name="DataContext" 
          connectionString="Data Source=(local);Initial Catalog=ECommerce;User Id=sa;Password=1234"            
          providerName="System.Data.SqlClient" />
   </connectionStrings>
