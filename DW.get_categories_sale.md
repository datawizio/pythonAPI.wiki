<table class="highlight tab-size js-file-line-container" data-tab-size="8">
    <tbody>
        <tr>
            <td id="LC211" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> Parameters:</span></td>
        </tr>
        <tr>
            <td id="L212" class="blob-num js-line-number" data-line-number="212">&nbsp;</td>
            <td id="LC212" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> ------------</span></td>
        </tr>
        <tr>
            <td id="L213" class="blob-num js-line-number" data-line-number="213">&nbsp;</td>
            <td id="LC213" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> categories: int,list</span></td>
        </tr>
        <tr>
            <td id="L214" class="blob-num js-line-number" data-line-number="214">&nbsp;</td>
            <td id="LC214" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> id категорії, або список з id по яких буде робитися вибірка</span></td>
        </tr>
        <tr>
            <td id="L215" class="blob-num js-line-number" data-line-number="215">&nbsp;</td>
            <td id="LC215" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> shops: int,list</span></td>
        </tr>
        <tr>
            <td id="L216" class="blob-num js-line-number" data-line-number="216">&nbsp;</td>
            <td id="LC216" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> id магазину, або список з id по яких буде робитися вибірка</span></td>
        </tr>
        <tr>
            <td id="L217" class="blob-num js-line-number" data-line-number="217">&nbsp;</td>
            <td id="LC217" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> weekday: int {понеділок - 0, неділя - 6}</span></td>
        </tr>
        <tr>
            <td id="L218" class="blob-num js-line-number" data-line-number="218">&nbsp;</td>
            <td id="LC218" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> день тижня по якому буде робитися вибірка</span></td>
        </tr>
        <tr>
            <td id="L219" class="blob-num js-line-number" data-line-number="219">&nbsp;</td>
            <td id="LC219" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> date_from: datetime</span></td>
        </tr>
        <tr>
            <td id="L220" class="blob-num js-line-number" data-line-number="220">&nbsp;</td>
            <td id="LC220" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> початкова дата вибірки</span></td>
        </tr>
        <tr>
            <td id="L221" class="blob-num js-line-number" data-line-number="221">&nbsp;</td>
            <td id="LC221" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> date_to: datetime</span></td>
        </tr>
        <tr>
            <td id="L222" class="blob-num js-line-number" data-line-number="222">&nbsp;</td>
            <td id="LC222" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> кінцева дата вибірки</span></td>
        </tr>
        <tr>
            <td id="L223" class="blob-num js-line-number" data-line-number="223">&nbsp;</td>
            <td id="LC223" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> Якщо проміжок [date_from, date_to] не заданий, вибірка буде за весь час існування магазину.</span></td>
        </tr>
        <tr>
            <td id="L224" class="blob-num js-line-number" data-line-number="224">&nbsp;</td>
            <td id="LC224" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> Якщо ж заданий тільки один з параметрів то замість іншого буде використанно перший</span></td>
        </tr>
        <tr>
            <td id="L225" class="blob-num js-line-number" data-line-number="225">&nbsp;</td>
            <td id="LC225" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> або останій день відповідно існування магазину.</span></td>
        </tr>
        <tr>
            <td id="L226" class="blob-num js-line-number" data-line-number="226">&nbsp;</td>
            <td id="LC226" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> interval: str,{"days","months","weeks","years", default: "days" }</span></td>
        </tr>
        <tr>
            <td id="L227" class="blob-num js-line-number" data-line-number="227">&nbsp;</td>
            <td id="LC227" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> залежно від параметра, результат буде згруповано по днях, тижях, місяцях, або роках.</span></td>
        </tr>
        <tr>
            <td id="L228" class="blob-num js-line-number" data-line-number="228">&nbsp;</td>
            <td id="LC228" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> by: str,</span></td>
        </tr>
        <tr>
            <td id="L229" class="blob-num js-line-number" data-line-number="229">&nbsp;</td>
            <td id="LC229" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> {"turnover": Оборот,</span></td>
        </tr>
        <tr>
            <td id="L230" class="blob-num js-line-number" data-line-number="230">&nbsp;</td>
            <td id="LC230" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> "qty": Кількість проданих товарів,</span></td>
        </tr>
        <tr>
            <td id="L231" class="blob-num js-line-number" data-line-number="231">&nbsp;</td>
            <td id="LC231" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> "stock_qty": Кількість товарів на залишку,</span></td>
        </tr>
        <tr>
            <td id="L232" class="blob-num js-line-number" data-line-number="232">&nbsp;</td>
            <td id="LC232" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> "profit": прибуток,</span></td>
        </tr>
        <tr>
            <td id="L233" class="blob-num js-line-number" data-line-number="233">&nbsp;</td>
            <td id="LC233" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> "stock_value": собівартість товарів на залишку,</span></td>
        </tr>
        <tr>
            <td id="L234" class="blob-num js-line-number" data-line-number="234">&nbsp;</td>
            <td id="LC234" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> "sold_product_value": собівартість проданих товарів,</span></td>
        </tr>
        <tr>
            <td id="L235" class="blob-num js-line-number" data-line-number="235">&nbsp;</td>
            <td id="LC235" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> default: "turnover"}</span></td>
        </tr>
        <tr>
            <td id="L236" class="blob-num js-line-number" data-line-number="236">&nbsp;</td>
            <td id="LC236" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> поле, по якому хочемо отримати результат вибірки.</span></td>
        </tr>
        <tr>
            <td id="L237" class="blob-num js-line-number" data-line-number="237">&nbsp;</td>
            <td id="LC237" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> show: str,</span></td>
        </tr>
        <tr>
            <td id="L238" class="blob-num js-line-number" data-line-number="238">&nbsp;</td>
            <td id="LC238" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> {"name": &lt;category_name&gt; для назв колонок,</span></td>
        </tr>
        <tr>
            <td id="L239" class="blob-num js-line-number" data-line-number="239">&nbsp;</td>
            <td id="LC239" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> "id": &lt;category_id&gt; для назв колонок,</span></td>
        </tr>
        <tr>
            <td id="L240" class="blob-num js-line-number" data-line-number="240">&nbsp;</td>
            <td id="LC240" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> "both": &lt;category_id&gt;_&lt;category_name&gt; для назв колонок,</span></td>
        </tr>
        <tr>
            <td id="L241" class="blob-num js-line-number" data-line-number="241">&nbsp;</td>
            <td id="LC241" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> default: "name"</span></td>
        </tr>
        <tr>
            <td id="L242" class="blob-num js-line-number" data-line-number="242">&nbsp;</td>
            <td id="LC242" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> Returns:</span></td>
        </tr>
        <tr>
            <td id="L243" class="blob-num js-line-number" data-line-number="243">&nbsp;</td>
            <td id="LC243" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> ------------</span></td>
        </tr>
        <tr>
            <td id="L244" class="blob-num js-line-number" data-line-number="244">&nbsp;</td>
            <td id="LC244" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> повертає об&rsquo;єкт DataFrame з результатами вибірки</span></td>
        </tr>
        <tr>
            <td id="L245" class="blob-num js-line-number" data-line-number="245">&nbsp;</td>
            <td id="LC245" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> _______________________________________</span></td>
        </tr>
        <tr>
            <td id="L246" class="blob-num js-line-number" data-line-number="246">&nbsp;</td>
            <td id="LC246" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> |category1|category2 |...categoryN|</span></td>
        </tr>
        <tr>
            <td id="L247" class="blob-num js-line-number" data-line-number="247">&nbsp;</td>
            <td id="LC247" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> _______________________________________</span></td>
        </tr>
        <tr>
            <td id="L248" class="blob-num js-line-number" data-line-number="248">&nbsp;</td>
            <td id="LC248" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> date1 | by | by | by |</span></td>
        </tr>
        <tr>
            <td id="L249" class="blob-num js-line-number" data-line-number="249">&nbsp;</td>
            <td id="LC249" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> date2 | by | by | by |</span></td>
        </tr>
        <tr>
            <td id="L250" class="blob-num js-line-number" data-line-number="250">&nbsp;</td>
            <td id="LC250" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> ...</span></td>
        </tr>
        <tr>
            <td id="L251" class="blob-num js-line-number" data-line-number="251">&nbsp;</td>
            <td id="LC251" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> dateN | by | by | by |</span></td>
        </tr>
        <tr>
            <td id="L252" class="blob-num js-line-number" data-line-number="252">&nbsp;</td>
            <td id="LC252" class="blob-code blob-code-inner js-file-line">&nbsp;</td>
        </tr>
        <tr>
            <td id="L253" class="blob-num js-line-number" data-line-number="253">&nbsp;</td>
            <td id="LC253" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> Examples</span></td>
        </tr>
        <tr>
            <td id="L254" class="blob-num js-line-number" data-line-number="254">&nbsp;</td>
            <td id="LC254" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> ------------</span></td>
        </tr>
        <tr>
            <td id="L255" class="blob-num js-line-number" data-line-number="255">&nbsp;</td>
            <td id="LC255" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> dw = datawiz.DW()</span></td>
        </tr>
        <tr>
            <td id="L256" class="blob-num js-line-number" data-line-number="256">&nbsp;</td>
            <td id="LC256" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> dw.get_categories_sale(categories = [50599, 50600, "sum"],by='turnover',</span></td>
        </tr>
        <tr>
            <td id="L257" class="blob-num js-line-number" data-line-number="257">&nbsp;</td>
            <td id="LC257" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> shops = [305, 306, 318, 321],</span></td>
        </tr>
        <tr>
            <td id="L258" class="blob-num js-line-number" data-line-number="258">&nbsp;</td>
            <td id="LC258" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> date_from = datetime.date(2015, 8, 9),</span></td>
        </tr>
        <tr>
            <td id="L259" class="blob-num js-line-number" data-line-number="259">&nbsp;</td>
            <td id="LC259" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> date_to = datetime.date(2015, 9, 9),</span></td>
        </tr>
        <tr>
            <td id="L260" class="blob-num js-line-number" data-line-number="260">&nbsp;</td>
            <td id="LC260" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> interval = datawiz.WEEKS)</span></td>
        </tr>
        <tr>
            <td id="L261" class="blob-num js-line-number" data-line-number="261">&nbsp;</td>
            <td id="LC261" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> Повернути дані обороту по категоріях з id [50599, 50600], від 9-8-2015 до 9-9-2015</span></td>
        </tr>
        <tr>
            <td id="L262" class="blob-num js-line-number" data-line-number="262">&nbsp;</td>
            <td id="LC262" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> по магазинах [305, 306, 318, 321], згрупованні по тижнях</span></td>
        </tr>
        <tr>
            <td id="L263" class="blob-num js-line-number" data-line-number="263">&nbsp;</td>
            <td id="LC263" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> Передавши параметр "sum" останнім елементом списку, отримаємо</span></td>
        </tr>
        <tr>
            <td id="L264" class="blob-num js-line-number" data-line-number="264">&nbsp;</td>
            <td id="LC264" class="blob-code blob-code-inner js-file-line"><span class="pl-s"> додаткову колонку з сумою відповідного показника</span></td>
        </tr>
    </tbody>
</table>