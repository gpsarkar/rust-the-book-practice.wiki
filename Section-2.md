# prelude

By default, Rust has a few items defined in the standard library that it brings into the scope of every program. This set is called the prelude.

# variables

	let apples = 5; // immutable
	let mut bananas = 5; // mutable

# references

	&guess; // immutable
	&mut guess // mutable

example of mutable reference

	io::stdin().read_line(&mut guess)


# Printing Values

	println!("You guessed: {}", guess);
	println!("x = {} and y = {}", x, y);


# Crates 

![image](https://user-images.githubusercontent.com/7769925/160462783-82eb6681-fa59-4acd-8ba7-ef953cfc8795.png)

	PS D:\personal\rust-the-book-practice\guessing_game> cargo build
		Updating crates.io index
		   Fetch [==============>          ]  60.36%, (40422/110243) resolving deltas