<script lang="ts" module>
  import { resolve } from '$app/paths';
  import type { Metadata } from '$lib/posts/index.ts';
  import Author from '$lib/component/post/Author.svelte';
  import Figure from '$lib/component/post/Figure.svelte';
  import Footnote from '$lib/component/post/Footnote.svelte';
  import Reference from '$lib/component/post/Reference.svelte';
  import UrlLink from '$lib/component/post/UrlLink.svelte';

  import image1 from './figure-1.png';
  import image2 from './figure-2.png';
  import image3 from './figure-3.png';
  import image4 from './figure-4.png';

  export const metadata: Metadata = {
    published: true,
    publicatedAt: '2026-11-30T14:30:01+0900',
    title: '交響曲第2番 ニ長調 作品43',
    composerSlug: 'sibelius',
    concertSlug: 'regular-18',
    tags: ['曲目解説', '第18回定期', 'シベリウス']
  };
</script>

<p>
  穏やかな弦楽器の和音が示す動機が、楽章をまたいで少しずつ形を変えながら、やがて壮大な響きへと成長してゆく。シベリウスの《交響曲第2番》は、こうした動機の変容を軸に展開する作品である。
</p>

<p>
  また、第1番と同じく、北欧の民謡への愛着も随所に見られる。主題の現れ方や展開の順序は、しばしば西欧の交響曲の慣習から予想されるものを裏切る。そのなかで、音楽は不安と安定、緊張と弛緩の間を揺れ動く。
</p>

<p>
  この作品が構想されたのは1901年、シベリウスがイタリアのラパッロに滞在していた時期である。その前年、彼はまだ幼い三女キルスティを腸チフスで亡くし、深い悲しみの中にあった。もちろん、この交響曲を娘への追悼や悲しみからの回復を直接描いた作品と断定することはできない。しかし、喪失を経験した作曲家が生み出した音楽は、悲しみを湛えつつも、どこか生を肯定するような力を宿している。
</p>

<p>
  第1楽章 Allegretto
  は、穏やかで牧歌的な表情を持つ。冒頭の弦楽器による和音は、最高部に上昇する3音の音型（Fis・G・A）を伴い、交響曲全体を貫く動機を形成している（譜例1）。木管楽器による第1主題とホルンの応答、弦楽器による劇的なエピソード、ピッツィカートに続く第2主題には、いずれも3音の順次進行のシルエットが浮かぶ。脅威を感じさせる瞬間も経て、終盤に冒頭の世界が回帰するが、その平穏な風景の奥にはすでに別の力が潜んでいる。
</p>

<Figure src={image1} caption="譜例1" maxHeightPx={204} />

<p>
  第2楽章 Tempo andante, ma rubato
  は、続く第3楽章と同様、A-B-A-Bと二つの対照的な楽句を併置させる形式をとる。これは、北欧の恋愛歌謡や舞踏歌謡によくみられる形式でもある。
</p>

<p>
  低弦のピッツィカートが刻む不穏な歩みの上に、ファゴットが重く沈み込むような第1主題（譜例2）を奏でる。その響きは、何か逃れがたいものが近づいてくることを予感させる。一方、弦楽器による第2主題（譜例3）は、祈りにも似た温かさを帯びる。
</p>

<Figure src={image2} caption="譜例2" maxHeightPx={111} />

<Figure src={image3} caption="譜例3" maxHeightPx={96} />

<p>
  この楽章には、死と救済、あるいは破壊と再生という対比を読み取る手がかりがある。1901年2月に書かれたスケッチには、ドン・ファンが死神と対峙する場面（※）を思わせる記述と、第1主題となるニ短調の旋律が書き留められている。またその2ヶ月後のスケッチには「Christus（キリスト）」と記された旋律が残され、これは第2主題の元となっている。前者は死や破滅を、後者は生と復活を象徴していると考えることもできる。第1番と同じく、構想の段階では文学的なイメージが作曲家のなかにあったことがうかがえる。しかし、完成した楽章に標題は記されず、二つの旋律は物語の登場人物としてではなく、対照的な性格を持つ主題として置かれている。
</p>

<Footnote>
  ※参考：曲目解説「<a
    class="related-article-link"
    href={resolve('/post/[slug]', { slug: '20221129-don-giovanni' })}
    >モーツァルト／歌劇『ドン・ジョヴァンニ』K. 527：序曲</a
  >」
</Footnote>

<p>
  二つの主題は対立し、交錯しながら進み、最後には明確な決着をつけないまま、二つのピッツィカートの音によって終わる。この終わり方は、第1番の第1楽章と終楽章に見られたものと同様の手法である。
</p>

<p>
  第3楽章 Vivacissimo
  は、せわしなく動き続ける音楽によって幕を開ける。弦楽器の細かな動きと木管楽器の旋律が交錯し、落ち着く場所を見つけられないかのように緊張が高まる。対照的に、中間部Lento
  e
  suaveではオーボエを中心とする、ゆったりとした旋律が現れる。一時は安らぎを取り戻したように感じられるものの、その静けさは長くは続かない。スケルツォが再び戻り、音楽は落ち着きと動揺の間を往復する。
</p>

<p>
  第2楽章と同様に、全く異質な楽句が並置され、静けさを得ても不安は消えない。そしてそこから逃れようとするかのように、音楽は勢いを増してゆく。やがて、第1楽章から姿を変えてきた上昇する3音の動機が、何かを探り当てようとするように繰り返し現れる。動機は繰り返されるたびに力を増し、音楽はattaccaの指示により、途切れることなく第4楽章
  Finale へと流れ込む。
</p>

<p>
  第4楽章では、その3音の動機（D・E・Fis）が輝かしい主題となり、金管楽器の響きを伴って力強く現れる。手探りするように繰り返されていた動機は、今や揺るぎない確信をもって歌われる。
</p>

<p>
  しかし、この終楽章でさえ手放しの凱歌ではない。副次的な主題では、第2楽章の脅威が再び姿を現す（譜例4）。
</p>

<Figure src={image4} caption="譜例4" maxHeightPx={87} />

<p>
  異なる性格の主題が交錯し、緊張は形を変えて何度も立ち現れる。それでも音楽は、冒頭から断片的に現れていた素材を次第に統合し、雄大な旋律として響かせる。終結部では、弦楽器のトレモロの上で、管楽器が上昇する3音の先の4音目（D・E・Fis・G）をついに歌い上げ、アーメン終止により全曲の幕を閉じる。
</p>

<p>
  この終結を、苦悩や恐怖との戦いの果てに得られる勝利と聴くことはできるだろう。第1番の解説で触れた自治をめぐる緊張がいっそう高まるなか、1902年に初演されたこの作品を、指揮者ロベルト・カヤヌスはロシアの圧政に対するフィンランドの抵抗と解放の物語として解釈した。あるいは前半で触れたように、娘の死という個人的な悲しみの克服として聴き取ることも可能かもしれない。
</p>

<p>
  しかし、シベリウス自身はこうした政治的・標題的な解釈を好まなかった。第2楽章のスケッチに書き留められた文学的なイメージも、完成した作品で標題として掲げられることはなかった。1934年、シベリウスはイギリスの批評家ウォルター・レッグに次のような言葉を残している。
</p>

<figure>
  <blockquote>
    私にとって、音楽は言葉が表現し尽くすところから始まります。情景は絵画で、戯曲は言葉で表現できます。しかし、交響曲は何よりもまず音楽であるべきなのです。
  </blockquote>
  <figcaption>シベリウス（1934年、ウォルター・レッグに対して）</figcaption>
</figure>

<p>
  第1番は、静かな二つのピッツィカートで閉じられ、その余韻を空の彼方へと残した。第2番でも同じ二つのピッツィカートが響くが、それは緩徐楽章の終わりにすぎない。音楽はその先へ進み、3音の動機は4音目へと届いて、オーケストラ全体の和音のなかで全曲が閉じられる。その響きに何を聴くかは、聴く者それぞれに委ねられている。
</p>

<Author>Vc. 阪内 佑利華</Author>

<Reference>
  <li>音楽之友社編, 1979,『最新名曲解説全集 交響曲Ⅱ』(第2巻), 東京都, 音楽之友社.</li>
  <li>神部智, 2017, 『作曲家◎人と作品 シベリウス』, 東京都, 音楽之友社.</li>
  <li>
    Helsingin Suomalainen Klubi, 2003, “Second symphony op. 43 (1902) - Jean Sibelius”, Helsinki.
    (Accessed 2026/11/18,
    <UrlLink url="https://www.sibelius.klubi.fi/english/musiikki/ork_sinf_02.htm" />)
  </li>
  <li>
    Oramo, Ilkka, 2018, “Symphony No.2 - Jean Sibelius (Program Note)”, 2018 March 16-18, Herbert
    Blomstedt (cond.), Los Angeles Philharmonic (orch.), Los Angels, Walt Disney Concert Hall.
    (Accessed 2026/11/18,
    <UrlLink url="https://www.laphil.com/works/symphony-no-2-sibelius" />)
  </li>
  <li>
    Shulman, Laurie, 2021, “Program Notes: Mozart’s Defiance”, 2022 January 28 and 29, Courtney
    Lewis (cond.), Conrad Tao (piano), Jacksonville Symphony (orch.), Florida, Jacoby Symphony Hall.
    (Accessed 2026/11/18,
    <UrlLink url="https://www.jaxsymphony.org/mozart-defiance-program-notes/" />)
  </li>
</Reference>

<style>
  .related-article-link {
    text-decoration: underline;
    text-underline-offset: 0.15em;
  }
</style>
