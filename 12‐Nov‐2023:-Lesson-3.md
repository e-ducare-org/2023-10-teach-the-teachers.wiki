# Today's Lesson: Introduction to Ruby and Ruby on Rails

## Introduction to Ruby, and Ruby on Rails

When students ask me 'what programming language should I learn?' there are multiple ways to answer the question.
* If the student simply wants to learn how to program and has not programmed before, I suggest learning [Ruby](https://www.ruby-lang.org/) and [Ruby on Rails](https://rubyonrails.org/). Ruby is a very simple and clean programming language that does not have complex syntax or punctuation; this allows student to understand programming concepts without syntax getting in the way.
* If the sudent has some basic knowledge of programming and is interested in learning a language as a way to find a career in programming, I suggest JavaScript with [Node.js](https://nodejs.org/en/learn), and Python with [Python](https://flask.palletsprojects.com/en/3.0.x/). 

GitHub Codespaces provide free programming environments for all these languages!

In this lesson we'll work in two different Codespaces to explore:

* Introduction to Ruby
* Introduction to Ruby on Rails

## Introduction to Ruby

One of the best (free!) resources for learning the Ruby language is Chris Pine's '[Learn to Program](https://pine.fm/LearnToProgram/chap_00.html)'; another is [Nicholas Johnson's - The Ruby Course](https://nicholasjohnson.com/ruby/). We will follow along in that text for a few lessons and give you some time to explore on your own before moving on to Ruby on Rails. These are both great teaching resources, and great learning resources.

First, let's all create a blank Codespace. 

1. Sign in to your GitHub account and navigate to your [Codespaces](https://github.com/codespaces).
2. Under 'Explore quick start templates', select 'Use this template' under the Blank quickstart
3. You will see an 'Explorer' on the left hand pane, a Welcome message, and a Terminal pane at the bottom of the page
4. We'll just use the Terminal for this lesson, so you can close the Welcome pane and increase the size of the terminal if you like
5. At the command prompt, type:
``ruby -v``
6. Make sure you see a response that shows you a Ruby version (it will likely be 3.x.x)

You're ready to program in Ruby! Most Linux distributions come pre-packaged with Ruby.

Some great resources for Ruby are listed in that book, here are a few more:
* [Ruby Cheatsheet](https://github.com/ThibaultJanBeyer/cheatsheets/blob/master/Ruby-Cheatsheet.md)
* [Nicholas Johnson - The Ruby Course](https://nicholasjohnson.com/ruby/)
* [Free Programming Books - Ruby](https://github.com/EbookFoundation/free-programming-books/blob/main/books/free-programming-books-langs.md#ruby)

In this introduction we will work through a few lessons from The Ruby Course, by Nichaolas Johnson.

Let's code!

We won't start by creating files, we'll just work the Ruby environment in your codespace.

* Start by typing the Interactive RuBy command at your shell command prompt:

`irb`
* Practice exiting irb, and starting it again (this will come in handy!). To exit irb and return to your shell command prompt enter:

`Ctrl-D`
* Get back into your Interactive RuBy environment, and type:

`puts "Hello Ruby!"`

* Try a few variable assignments and try to create a hello message with your name. For example:

`my_name = "Paula"`
`puts "Hello " + my_name`

* You can see in the example above that we can the `+` operator is used to concatenate strings, and that strings are characters surrounded with double quotes. 

* Of course, the `+` operator, and others, apply to numbers as well. Try some of the exercises from the section on 'Integers', for example:

  `1 + 2`
    `=> 3`

  `5 - 1`
    `=> 4`

  `3 * 4`
    `=> 12`

  `4 / 2`
    `=> 2`

* Ruby also has iterators that allow you to repeat blocks of code. For example, try:

`10.times { puts "hello" }`

Now that you've worked through some simple examples, let's do an exercise from the book, or have a look at some [Ruby examples from this repository](https://github.com/PaulaPaul/2015-07-ruby-intro) for ideas.


## Introduction to Ruby on Rails

The command line is great, but let's build a real web application. For that we will use a framework that incorporates Ruby, called Ruby on Rails.

There is a terrific overview of the [Ruby on Rails framework in this cheatsheet](https://gist.github.com/mdang/95b4f54cadf12e7e0415).

We won't need to do all the complex setup, because Codespaces will create a Rails application for us!

* First, shut down your ruby Codespace, going back to your [Codespaces](https://github.com/codespaces) list and stop your codespace (it will be listed under 'Created from a Template'.
* Now, from the Codespaces templates list, click on '**see all**' under the templates list and select the "Ruby on Rails" template.
* Wait for your first Rails app to appear!
* Now, you can use some of your HTML and CSS skills to customize the home page. Make it your own!
* Notice the page is named 'index.html.erb' - that means any Ruby embedded in the page will be processed before it it rendered. Let's try it. Add some Ruby to the 'index.html.erb' page and refresh the view:

   `<p class="small">`

      `Edit <code>app/views/hello/index.html.erb</code> and see changes live!`

      `<p>`

        `<p>Today is <%= Date.today %>.  Have a great day! </p>`

        `<p>By the way, today is <%= Date::DAYNAMES[Date.today.wday] %>.</p>`

      `</p>  `

    `</p>`

Have some fun!

## Saving your work

When you create or modify files in a Codespace, you can commit (save) those changes using Git.

* From a terminal prompt enter:

`git status `

`git add .`

`git commit -m 'saving my work'`

This will save your changes in your Codespace for next time.

## Learning more

* There are many things you can do with a Rails application, including storing data, and interacting with people who use your application. Additional resources for this can be found below:

  * [A guide to the Rails Command Line](https://guides.rubyonrails.org/v2.3/command_line.html)
  * [Ruby on Rails](https://rubyonrails.org/)
  * [Getting Started with Rails](https://guides.rubyonrails.org/getting_started.html)
  * [Free Programming Books - Ruby on Rails](https://github.com/EbookFoundation/free-programming-books/blob/main/books/free-programming-books-langs.md#ruby-on-rails)

* Remember, when you see all the setup work in these guides, that has been taken care of with the Rails Codespaces Template, or you can use a blank Codespaces template and work through the setup on your own to create your Rails environment 'from scratch.
















