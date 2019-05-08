Welcome to the test_teams_link wiki!

## GitHub Markdown engine can handle syntax highlighting

R:
```R
print(sample(1:3))
print(sample(1:3, size=3, replace=FALSE))  # same as previous line
print(sample(c(2,5,3), size=4, replace=TRUE)
print(sample(1:2, size=10, prob=c(1,3), replace=TRUE))
```

Ruby:
```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```

C:
```C
    #include <stdio.h>
     
    int main()
    {
      printf("Hello World\n");
      return 0;
    }
```

Java:
```Java
public class MyClass {
  public static void main(String[] args) {
    System.out.println("Hello World");
  }
} 
```