ZestCMS use a home-made light Template Engine.

## For developpers

For create a new template, you have to put the filename in the constructor :

    $tpl = new Template('article.tpl');

Now you can assign datas to this template. Datas can be string, numeric, array or objects.

Assign datas like this :

    $tpl->set('my_var', 'This is a sample text');
    $tpl->set('second_var', new Object());

Finally, you have to add the template in a response to display it.

## For designers

 