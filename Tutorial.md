No arquivo forms.py, crie um formulário para editar os campos de usuário:

```python
from django import forms
from django.contrib.auth.models import User

class UserEditForm(forms.ModelForm):
    class Meta:
        model = User
        fields = ['username', 'email', 'first_name', 'last_name']
```

No views.py, crie uma view para renderizar o formulário e atualizar o usuário:

```python
from django.shortcuts import render, redirect
from django.contrib.auth.decorators import login_required
from .forms import UserEditForm

@login_required
def edit_profile(request):
    if request.method == 'POST':
        form = UserEditForm(request.POST, instance=request.user)
        if form.is_valid():
            form.save()
            return redirect('/')
    else:
        form = UserEditForm(instance=request.user)
    return render(request, 'edit_profile.html', {'form': form})
```
```
```

No templates/edit_profile.html, crie o formulário para o usuário editar seus dados:

```python
 <form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Salvar Alterações</button>
</form>
```
<br>
No urls.py, adicione uma rota para essa view:

```python
from django.urls import path
from . import views

urlpatterns = [
    path('edit-profile/', views.edit_profile, name='edit_profile'),
]
```
<br>
No base.html, adicione o link pra edição do usuário:

```python
<li class="nav-item">
  <a class="nav-link nav-title" href="{% url 'edit_profile' %}">Usuário</a>
</li>
```