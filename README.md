# 🎯 EditorConfig for .NET Projects

> *Consistency is the playground of dull minds.* — **Yuval Noah Harari**  
> *But consistent code formatting is the playground of efficient teams.* — **This EditorConfig**

[![EditorConfig](https://img.shields.io/badge/EditorConfig-✓-success)](https://editorconfig.org)
[![.NET](https://img.shields.io/badge/.NET-C%23-512BD4)](https://dotnet.microsoft.com/)
[![Code Style](https://img.shields.io/badge/code%20style-consistent-brightgreen)](/)

---

## 📖 What is EditorConfig?

**EditorConfig** helps maintain consistent coding styles across different editors and IDEs. This configuration file defines coding standards that are automatically applied when you open files, ensuring every team member works with the same formatting rules — regardless of their IDE preferences.

**Why it matters:**
- ✨ Zero configuration debates
- 🤝 Seamless team collaboration  
- 🔧 Works across Visual Studio, VS Code, Rider, and more
- 📏 Enforces style at the editor level, not just at build time

---

## 🎨 What This Configuration Does

### **Code Style Philosophy**

This `.editorconfig` embodies modern C# best practices with an opinionated, clean approach:

#### **🔹 Naming Conventions**
- **Interfaces**: `IPascalCase` — Because tradition matters
- **Private Fields**: `_camelCase` — Instantly recognizable
- **Constants**: `PascalCase` — Clean and clear
- **Parameters**: `camelCase` — Standard and readable

#### **🔹 Modern C# Features**
- ✅ **File-scoped namespaces** (C# 10+) — Less nesting, more clarity
- ✅ **Pattern matching** over traditional type checks
- ✅ **Switch expressions** for concise control flow
- ✅ **var usage** encouraged where type is obvious

#### **🔹 Code Structure**
- **Braces**: Required for all control structures (no one-liners without braces)
- **Indentation**: 4 spaces for C# files
- **New lines**: Allman-style bracing (braces on new lines)
- **Expression bodies**: Only when single-line for clarity

#### **🔹 Quality Enforcement**
- ⚠️ Warnings for style violations
- ❌ Errors for unused imports
- 📦 System directives sorted first
- 🧹 Readonly fields enforced where possible

---

## 🚀 Quick Start

### **1. Drop it in your solution root**
```bash
cp .editorconfig /path/to/your/solution/
```

### **2. Open your project**
Your IDE will automatically detect and apply the rules.

### **3. That's it**
No configuration, no plugins, no hassle.

---

## 💡 IDE Support

| IDE | Support | Notes |
|-----|---------|-------|
| **Visual Studio** | ✅ Native | Full support since VS 2017 |
| **VS Code** | ✅ Extension | Install [EditorConfig extension](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig) |
| **JetBrains Rider** | ✅ Native | Built-in support |
| **Visual Studio for Mac** | ✅ Native | Supported |
| **Neovim** | ✅ Plugin/LSP | LSPs pick it up automatically, or use [editorconfig-vim](https://github.com/editorconfig/editorconfig-vim) |
| **Emacs** | ✅ Package/LSP | LSPs pick it up automatically, or use [editorconfig-emacs](https://github.com/editorconfig/editorconfig-emacs) |

---

## 🎯 What Gets Enforced

```csharp
// ✅ GOOD - Follows this EditorConfig
namespace MyApp;  // File-scoped namespace

public interface IUserService  // Interface with I prefix
{
    Task<User> GetUserAsync(int userId);  // camelCase parameter
}

public class UserService : IUserService
{
    private readonly ILogger _logger;  // _camelCase private field
    private const int MaxRetries = 3;  // PascalCase constant
    
    public Task<User> GetUserAsync(int userId)  // var used appropriately
    {
        var user = await _repository.FindAsync(userId);
        
        return user switch  // Switch expression
        {
            null => throw new NotFoundException(),
            _ => user
        };
    }
}

// ❌ BAD - Violates rules
namespace MyApp {  // Should be file-scoped
    public interface UserService { }  // Missing I prefix
    
    public class Impl {
        private readonly ILogger logger;  // Missing underscore
        private const int max_retries = 3;  // Should be PascalCase
    }
}
```

---

## 🛠️ Customization

This configuration is **opinionated but flexible**. To adjust:

1. **Edit** [.editorconfig](.editorconfig)
2. **Adjust severity levels**:
   - `none` — Disabled
   - `suggestion` — Gray underline
   - `warning` — Yellow squiggle
   - `error` — Red squiggle (breaks build)
3. **Save** and your IDE will reload automatically

---

## 📚 Learn More

- [EditorConfig Official Site](https://editorconfig.org/)
- [Microsoft .NET Code Style Rules](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/style-rules/)
- [C# Coding Conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)

---

## 📜 License

This EditorConfig is free to use, modify, and distribute. Make it yours.

---

## 🤝 Contributing

Found a rule that doesn't work for your team? Open an issue or submit a PR. Let's make .NET code beautiful together.

---

<div align="center">

**One EditorConfig to rule them all** 👑

*Crafted with precision for .NET teams who value consistency*

</div>
