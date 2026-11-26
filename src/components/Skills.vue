<template>
    <section class="skills section" id="skills">
        <div class="skills__container container grid">
            <div class="skills__data">

                <h2 class="section__title">
                    Minhas <span>Habilidades</span>
                </h2>

                <p class="skills__description">
                    As tecnologias que uso no dia a dia para desenvolver lojas, interfaces e projetos pessoais.
                </p>

                <a href="#projects" class="button">Ver Projetos</a>
            </div>

            <div class="skills__content">
                <ol class="skills__group">
                    <li class="skills__item">HTML & SCSS</li>
                    <li class="skills__item">JavaScript</li>
                    <li class="skills__item">TypeScript</li>
                    <li class="skills__item">Vue 3 & Pinia</li>
                </ol>

                <ol class="skills__group" start="5">
                    <li class="skills__item">Git & GitHub</li>
                    <li class="skills__item">Bootstrap & Webpack</li>
                    <li class="skills__item">IA aplicada (MCP, RAG)</li>
                    <li class="skills__item">React & Next.js <small>(estudando)</small></li>
                </ol>
            </div>
        </div>
    </section>
</template>

<style lang="scss">
    .skills {
        background-color: var(--container-color);
        display: flex;
        align-content: center;
        justify-content: center;

        &__container {
            padding-bottom: 2rem;
            row-gap: 3.5rem;
            @media screen and (min-width: 576px) {
                grid-template-columns: 360px;
                justify-content: center;
            }

            @media screen and (min-width: 768px) {
                grid-template-columns: repeat(2, 1fr);
                align-items: center;
            }

            @media screen and (min-width: 1152px) {
                grid-template-columns:  340px 425px;
                column-gap: 10rem;
                padding-bottom: 4rem;
            }

            .skills__data {
                text-align: center;

                @media screen and (min-width: 768px) {
                    text-align: initial;

                    .section__title{
                        text-align: initial;

                        span {
                            color: var(--first-color);
                        }
                    }
                }

                .skills__description {
                    margin-bottom: 2rem;   

                    @media screen and (min-width: 1152px) {
                        margin-bottom: 3rem;
                    }
                }
            }

            .skills__content, .skills__group {
                display: grid;
            }

            .skills__content {
                grid-template-columns: repeat(2, max-content);
                column-gap: 4rem;
                justify-content: center;
                align-items: baseline;

                @media screen and (min-width: 1152px) {
                    column-gap: 8rem;
                }
            }

            .skills__group {
                row-gap: 1rem;
                list-style: decimal-leading-zero;

                @media screen and (min-width: 1152px) {
                    row-gap: 1.5rem;

                    .skills__item {
                        font-size: var(--h3-font-size);
                    }
                }

                .skills__item {
                    font-weight: var(--font-medium);
                    color: var(--title-color);

                    &::marker {
                        color: var(--first-color);
                    }
                }
            }
        }

        @media screen and (max-width: 320px) {
            .skills__content {
                grid-template-columns: max-content;
                row-gap: 1rem;
            }
        }
    }
</style>

<script>
export default {
    name: 'Skills'
}
</script>