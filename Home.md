Welcome to the Custom Grid 


`<ScrollView>
     <custom:GridView x:Name="MyDynamicGrid" 
		      HorizontalOptions="FillAndExpand" 
		      Grid.Row="1" 
		      VerticalOptions="FillAndExpand" 
		      RowSpacing="10" 
		      ColumnSpacing="10" 
		      MaxColumns="2" 
		      Padding="20" 
		      ItemTemplate="{Binding TemplateMain}"
		      ItemsSource="{Binding LstCustomData}" 
		      Command="{Binding ClickCommand}"
		      IsClippedToBounds="False">
                <custom:GridView.TileHeight>
                    <OnPlatform x:TypeArguments="x:Single" iOS="120" Android="120" WinPhone="120" />
                </custom:GridView.TileHeight>
     </custom:GridView>
</ScrollView>`