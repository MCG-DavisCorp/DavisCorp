import { useState } from "react";
import { Link } from "react-router";
import { ArrowRight } from "lucide-react";
import { Seo } from "@/components/Seo";
import { Brand } from "@/components/Brand";
import { GlazeRail, glazes } from "@/components/GlazeRail";
import { business } from "@/content/business";

const glazeImage: Record<string, string> = {
  Moss: "/images/hero-bowl.webp", Ivory: "/images/bowl-cream.webp", Sage: "/images/tumbler-sage.webp", Rust: "/images/vase-rust.webp", Blue: "/images/cup-cobalt.webp",
};
const glazeAlt: Record<string, string> = {
  Moss: "Deep moss-glazed handmade stoneware bowl", Ivory: "Cream stoneware bowl", Sage: "Sage stoneware tumbler", Rust: "Rust-glazed bud vase", Blue: "Cobalt-glazed coffee cup",
};

export default function Home() {
  const [selected, setSelected] = useState("Moss");
  return (
      <main>
        <Seo title="SNM Studio | Handmade ceramics in Cagayan de Oro" description="Explore hand-thrown stoneware and hands-on pottery workshops at SNM Studio in Cagayan de Oro." />
        <section className="mx-auto grid max-w-content items-center gap-10 px-gutter pb-section pt-10 md:grid-cols-12 md:pt-16">
          <div className="order-2 md:order-1 md:col-span-6">
            <p className="mb-4 text-sm font-semibold tracking-wide text-muted-foreground">Cagayan de Oro · handmade stoneware</p>
            <h1 className="max-w-xl text-[clamp(2.8rem,6vw,5.6rem)]">Clay, shaped for <em className="text-primary">everyday</em> life.</h1>
            <p className="mt-5 max-w-lg text-lg text-muted-foreground">SNM Studio makes functional ceramics and welcomes curious hands to the wheel.</p>
            <div className="mt-8 flex flex-wrap gap-3">
              <Link to="/shop" className="inline-flex min-h-11 items-center justify-center gap-2 rounded-full bg-primary px-6 py-3 font-semibold text-primary-foreground transition-colors hover:bg-foreground focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-ring">See the shop <ArrowRight aria-hidden="true" className="size-4" /></Link>
              <Link to="/workshops" className="inline-flex min-h-11 items-center justify-center rounded-full border border-foreground/30 px-6 py-3 font-semibold hover:bg-accent focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-ring">Book a workshop</Link>
            </div>
            <div className="mt-9"><GlazeRail onChange={setSelected} /></div>
          </div>
          <figure className="relative order-1 mx-auto w-full max-w-md md:order-2 md:col-span-6 md:max-w-none">
            <div className="overflow-hidden rounded-t-[48%] rounded-b-[2.5rem] bg-accent shadow-card">
              <img src={glazeImage[selected]} alt={glazeAlt[selected]} width={1080} height={1440} fetchPriority="high" className="aspect-[3/4] w-full object-cover transition-opacity duration-200" />
            </div>
            <figcaption className="absolute -bottom-5 left-3 rounded-full bg-card px-5 py-3 text-sm shadow-card md:-left-5">A glaze, a shape, a small difference.</figcaption>
          </figure>
        </section>
        <div className="border-y border-border bg-card py-5">
          <div className="mx-auto flex max-w-content flex-wrap justify-center gap-x-8 gap-y-2 px-gutter font-display text-lg text-muted-foreground"><span>Thrown by hand</span><span aria-hidden="true">✳</span><span>Glazed in small batches</span><span aria-hidden="true">✳</span><span>Made in Cagayan de Oro</span></div>
        </div>
        <section className="bg-accent px-gutter py-section">
          <div className="mx-auto grid max-w-content items-center gap-10 md:grid-cols-12">
            <div className="md:col-span-7"><img src="/images/studio-hands.webp" alt="Hands shaping clay on a pottery wheel" width={1880} height={1158} loading="lazy" className="aspect-[4/3] w-full rounded-[2rem] object-cover" /></div>
            <div className="md:col-span-5 md:pl-6"><p className="text-sm font-semibold text-muted-foreground">At the studio</p><h2 className="mt-3 text-4xl md:text-5xl">Made slowly, with hands in the clay.</h2><p className="mt-5 text-lg text-muted-foreground">Every piece begins at the wheel, then dries, gets its first firing, and finds its finish in glaze. The small variations are part of the making.</p><Link to="/story" className="mt-6 inline-flex min-h-11 items-center gap-2 font-semibold text-primary underline-offset-4 hover:underline">See how we work <ArrowRight aria-hidden="true" className="size-4" /></Link></div>
          </div>
        </section>
        <section className="bg-foreground px-gutter py-section text-background">
          <div className="mx-auto max-w-content"><p className="max-w-5xl font-display text-[clamp(2.5rem,7vw,6.5rem)] leading-none">Useful things, made to hold a little <em>attention.</em></p><p className="mt-7 max-w-xl text-lg text-background/80">Come for a finished piece, or make one yourself at the wheel. The studio is in {business.address}.</p></div>
        </section>
        <section className="mx-auto grid max-w-content gap-10 px-gutter py-section md:grid-cols-2 md:items-start">
          <div><p className="text-sm font-semibold text-muted-foreground">Find the studio</p><h2 className="mt-3 text-4xl">A little clay time in CDO</h2><address className="mt-5 not-italic text-lg">{business.address}</address><p className="mt-3 text-muted-foreground">{business.hours.map((h) => `${h.days}: ${h.hours}`).join(" · ")}</p><a href={`tel:${business.phone.replaceAll(" ", "")}`} className="mt-4 inline-block min-h-11 py-2 font-semibold underline underline-offset-4">{business.phone}</a></div>
          <div className="rounded-[2rem] bg-accent p-8 md:p-10"><Brand /><p className="mt-5 max-w-md text-lg">Studio visits are arranged by appointment. Write to us to ask about a piece or a class.</p><a href={`mailto:${business.email}`} className="mt-5 inline-flex min-h-11 items-center gap-2 rounded-full bg-primary px-6 py-3 font-semibold text-primary-foreground hover:bg-foreground">Email the studio <ArrowRight aria-hidden="true" className="size-4" /></a></div>
        </section>
      </main>
  );
}
