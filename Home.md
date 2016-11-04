{{extend 'layout.html'}}
<h2>Informe o que você quer?</h2>
{{=form}}

<h2>Sua mensagens</h2>
<table class="table">
    {{for row in rows:}}
    <tr>
        <td><a href="{{=URL('show',args=row.id)}}">{{=row.title}}</a></td>
        <td>{{=row.time_stamp}}</td>
    </tr>
    {{pass}}
</table>

