# avalonia_ui_study6

## 概要
* C# の UI フレームワーク Avalonia UI を XAML ではなく C# コードで記述できる Avalonia.Markup.Declarative を試してみた

![alt text](docs/images/1756326778700.png)

### Avalonia UI
https://avaloniaui.net/  
Avalonia は、.NET 向けのクロスプラットフォーム UI フレームワークです。柔軟なスタイリングシステムを提供し、Windows、macOS、Linux、iOS、Android、WebAssembly など幅広いプラットフォームをサポートしています。Avalonia は成熟しており、本番環境での使用にも対応しており、Schneider Electric、Unity、JetBrains、GitHub などの企業で使用されています。

多くの人から WPF の精神的後継者とみなされている Avalonia UI は、クロスプラットフォームアプリケーションを開発する XAML 開発者に、使い慣れた最新の開発エクスペリエンスを提供します。Avalonia UI は WPF に似ていますが、完全なコピーではなく、多くの改良点が見られます。  


### Avalonia.Markup.Declarative
https://github.com/AvaloniaUI/Avalonia.Markup.Declarative   
Avalonia.Markup.Declarative は、XAML ではなく C# コードを使用してビュー/マークアップを定義するための、Avalonia のコントロールの基本クラスと拡張メソッドのセットです。  
Blazor を参考にした MVU パターンと、従来の Avalonia/Wpf の MVVM パターンの両方をサポートしています。

```cs
public class Counter : ComponentBase
{
    private int count = 0;

    protected override object Build() =>
        new StackPanel()
            .Children(
                new TextBlock()
                    .Text(() => $"Count: {count}"),
                new Button()
                    .Content("Click me")
                    .OnClick(e =>
                    {
                        count++;
                        StateHasChanged();
                    })
            );
}
```

![alt text](docs/images/1756326688719.png)

参考にしたサンプル  
https://github.com/AvaloniaUI/Avalonia.Markup.Declarative/tree/ec9c3f96927659d6196e4baaf431413fe69ef2c7/src/Samples/MvuTemplate  

## 詳細

```
dotnet new globaljson --sdk-version 8.0.400 --roll-forward latestFeature
dotnet new gitignore
dotnet new console
dotnet add package Avalonia.Markup.Declarative --version 11.3.0-beta10
dotnet add package Avalonia.Desktop
dotnet add package Avalonia.Diagnostics
dotnet add package Avalonia.Themes.Fluent
dotnet add package Avalonia.Controls.DataGrid
dotnet add package Microsoft.Extensions.DependencyInjection
```

```
dotnet tool install --global AvaloniaExtensionGenerator
avalonia-amd-gen
```
※ControlExtensions.Generated フォルダが作成され DataGrid などの標準以外のコントロールの Extensions を記述した CS ファイルが作成される。  
※Avalonia.Markup.Declarative 名前空間に作られるので Avalonia.Markup.Declarative を using していればそのまま利用可能。  

実行
```
dotnet run
```

ホットリロードも対応
```
dotnet watch
```

ソースジェネレータ　※TODO
```
dotnet add package Avalonia.Markup.Declarative.SourceGenerator --version 11.3.0-beta10
```
※error: パッケージ 'Avalonia.Markup.Declarative.SourceGenerator' はプロジェクト '/home/tobotobo/Desktop/projects/avalonia_ui_study6/avalonia_ui_study6.csproj' の 'all' フレームワークとの互換性がありません。