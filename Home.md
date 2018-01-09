# Initial findings

https://github.com/SowmyaSv/redis.git SowmyaSv/redis

https://clbin.com 2>/dev/null
Status:Red

## File types

Which file extensions did you enable linting, and which bears were used?
**.yml, **.c, **.h, **.lua, **.css, **.cpp, **.html, **.md, **.rb, **.hpp, **.markdown
ignore = 
[yaml]
bears = YAMLLintBear, LineLengthBear
files = **.yml
[html]
bears = HTMLLintBear, BootLintBear, LineLengthBear
files = **.html
[ruby]
bears = LineLengthBear, RubySmellBear, RuboCopBear, RubySyntaxBear
files = **.rb
[c]
bears = CSecurityBear, GNUIndentBear, ClangComplexityBear
files = **.c, **.h
[markdown]
bears = MarkdownBear, LineLengthBear
files = **.md, **.markdown
[c++]
bears = CPPCheckBear, GNUIndentBear, CPPCleanBear, ClangComplexityBear
files = **.h, **.cpp, **.hpp
[lua]
bears = LuaLintBear, LineLengthBear
files = **.lua
[css]
bears = CSSLintBear
files = **.css

Which file types are not supported?

<file extensions from your first build which coala-quickstart ignored>
.lua
.html

Which file types had errors? ...

## Errors

deps/jemalloc/test/include/test/SFMT-params607.h
deps/hiredis/.travis.yml
/app/deps/jemalloc/doc/jemalloc.html