Last updated: 2026-12-06

# مكتبة groundingdino_py للغة APL

مكتبة groundingdino للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `groundingdino`.

## التثبيت

```
عمار مكتبة تحميل groundingdino_py
```

أو من داخل مشروعك:

```apl
استورد groundingdino
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `groundingdino`، فلازم تكون متسطبة:

```
pip install groundingdino-py
```

## الكلمات اللي بتضيفها

**256 عنصراً عربياً** (الدوال: 254، الثوابت: 2).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `جراوندينجدينو_داتاسيتس_ترانسفورمس_إلى_تينسور` | `groundingdino.datasets.transforms.ToTensor` | دالة |
| `جراوندينجدينو_داتاسيتس_ترانسفورمس_حشو` | `groundingdino.datasets.transforms.pad` | دالة |
| `جراوندينجدينو_داتاسيتس_ترانسفورمس_ريسيز` | `groundingdino.datasets.transforms.resize` | دالة |
| `جراوندينجدينو_داتاسيتس_ترانسفورمس_ريسيز_ديبوج` | `groundingdino.datasets.transforms.ResizeDebug` | دالة |
| `جراوندينجدينو_داتاسيتس_ترانسفورمس_سينتير_كروب` | `groundingdino.datasets.transforms.CenterCrop` | دالة |
| `جراوندينجدينو_داتاسيتس_ترانسفورمس_عشوائي_حجم_كروب` | `groundingdino.datasets.transforms.RandomSizeCrop` | دالة |
| `جراوندينجدينو_داتاسيتس_ترانسفورمس_عشوائي_حشو` | `groundingdino.datasets.transforms.RandomPad` | دالة |
| `جراوندينجدينو_داتاسيتس_ترانسفورمس_عشوائي_ريسيز` | `groundingdino.datasets.transforms.RandomResize` | دالة |
| `جراوندينجدينو_داتاسيتس_ترانسفورمس_عشوائي_سيليكت` | `groundingdino.datasets.transforms.RandomSelect` | دالة |
| `جراوندينجدينو_داتاسيتس_ترانسفورمس_عشوائي_كروب` | `groundingdino.datasets.transforms.RandomCrop` | دالة |
| `جراوندينجدينو_داتاسيتس_ترانسفورمس_عشوائي_هوريزونتال_فليب` | `groundingdino.datasets.transforms.RandomHorizontalFlip` | دالة |
| `جراوندينجدينو_داتاسيتس_ترانسفورمس_عشوائي_يراسينج` | `groundingdino.datasets.transforms.RandomErasing` | دالة |
| `جراوندينجدينو_داتاسيتس_ترانسفورمس_كروب` | `groundingdino.datasets.transforms.crop` | دالة |
| `جراوندينجدينو_داتاسيتس_ترانسفورمس_كومبوس` | `groundingdino.datasets.transforms.Compose` | دالة |
| `جراوندينجدينو_داتاسيتس_ترانسفورمس_نورماليز` | `groundingdino.datasets.transforms.Normalize` | دالة |
| `جراوندينجدينو_داتاسيتس_ترانسفورمس_هفليب` | `groundingdino.datasets.transforms.hflip` | دالة |
| `جراوندينجدينو_موديلس_بويلد_موديل` | `groundingdino.models.build_model` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_باكبون_باكبون` | `groundingdino.models.GroundingDINO.backbone.backbone.Backbone` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_باكبون_باكبون_أساس` | `groundingdino.models.GroundingDINO.backbone.backbone.BackboneBase` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_باكبون_باكبون_أساس_فوروارد` | `groundingdino.models.GroundingDINO.backbone.backbone.BackboneBase.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_باكبون_بويلد_باكبون` | `groundingdino.models.GroundingDINO.backbone.backbone.build_backbone` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_باكبون_جوينير` | `groundingdino.models.GroundingDINO.backbone.backbone.Joiner` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_باكبون_جوينير_فوروارد` | `groundingdino.models.GroundingDINO.backbone.backbone.Joiner.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_باكبون_فروزين_باتش_نورم_2_د` | `groundingdino.models.GroundingDINO.backbone.backbone.FrozenBatchNorm2d` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_باكبون_فروزين_باتش_نورم_2_د_فوروارد` | `groundingdino.models.GroundingDINO.backbone.backbone.FrozenBatchNorm2d.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_بوسيتيون_ينكودينج_بوسيتيون_يمبيدينج_سين` | `groundingdino.models.GroundingDINO.backbone.position_encoding.PositionEmbeddingSine` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_بوسيتيون_ينكودينج_بوسيتيون_يمبيدينج_سين_HW` | `groundingdino.models.GroundingDINO.backbone.position_encoding.PositionEmbeddingSineHW` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_بوسيتيون_ينكودينج_بوسيتيون_يمبيدينج_سين_HW_فوروارد` | `groundingdino.models.GroundingDINO.backbone.position_encoding.PositionEmbeddingSineHW.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_بوسيتيون_ينكودينج_بوسيتيون_يمبيدينج_سين_فوروارد` | `groundingdino.models.GroundingDINO.backbone.position_encoding.PositionEmbeddingSine.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_بوسيتيون_ينكودينج_بوسيتيون_يمبيدينج_ليرنيد` | `groundingdino.models.GroundingDINO.backbone.position_encoding.PositionEmbeddingLearned` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_بوسيتيون_ينكودينج_بوسيتيون_يمبيدينج_ليرنيد_ريسيت_باراميتيرس` | `groundingdino.models.GroundingDINO.backbone.position_encoding.PositionEmbeddingLearned.reset_parameters` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_بوسيتيون_ينكودينج_بوسيتيون_يمبيدينج_ليرنيد_فوروارد` | `groundingdino.models.GroundingDINO.backbone.position_encoding.PositionEmbeddingLearned.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_بوسيتيون_ينكودينج_بويلد_بوسيتيون_ينكودينج` | `groundingdino.models.GroundingDINO.backbone.position_encoding.build_position_encoding` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_سوين_ترانسفورمير_باتش_ميرجينج` | `groundingdino.models.GroundingDINO.backbone.swin_transformer.PatchMerging` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_سوين_ترانسفورمير_باتش_ميرجينج_فوروارد` | `groundingdino.models.GroundingDINO.backbone.swin_transformer.PatchMerging.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_سوين_ترانسفورمير_باتش_يمبيد` | `groundingdino.models.GroundingDINO.backbone.swin_transformer.PatchEmbed` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_سوين_ترانسفورمير_باتش_يمبيد_فوروارد` | `groundingdino.models.GroundingDINO.backbone.swin_transformer.PatchEmbed.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_سوين_ترانسفورمير_باسيك_لير` | `groundingdino.models.GroundingDINO.backbone.swin_transformer.BasicLayer` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_سوين_ترانسفورمير_باسيك_لير_فوروارد` | `groundingdino.models.GroundingDINO.backbone.swin_transformer.BasicLayer.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_سوين_ترانسفورمير_بويلد_سوين_ترانسفورمير` | `groundingdino.models.GroundingDINO.backbone.swin_transformer.build_swin_transformer` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_سوين_ترانسفورمير_سوين_ترانسفورمير` | `groundingdino.models.GroundingDINO.backbone.swin_transformer.SwinTransformer` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_سوين_ترانسفورمير_سوين_ترانسفورمير_بلوك` | `groundingdino.models.GroundingDINO.backbone.swin_transformer.SwinTransformerBlock` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_سوين_ترانسفورمير_سوين_ترانسفورمير_بلوك_فوروارد` | `groundingdino.models.GroundingDINO.backbone.swin_transformer.SwinTransformerBlock.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_سوين_ترانسفورمير_سوين_ترانسفورمير_ترين` | `groundingdino.models.GroundingDINO.backbone.swin_transformer.SwinTransformer.train` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_سوين_ترانسفورمير_سوين_ترانسفورمير_فوروارد` | `groundingdino.models.GroundingDINO.backbone.swin_transformer.SwinTransformer.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_سوين_ترانسفورمير_سوين_ترانسفورمير_فوروارد_راو` | `groundingdino.models.GroundingDINO.backbone.swin_transformer.SwinTransformer.forward_raw` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_سوين_ترانسفورمير_ملب` | `groundingdino.models.GroundingDINO.backbone.swin_transformer.Mlp` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_سوين_ترانسفورمير_ملب_فوروارد` | `groundingdino.models.GroundingDINO.backbone.swin_transformer.Mlp.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_سوين_ترانسفورمير_نافذة_اتينتيون` | `groundingdino.models.GroundingDINO.backbone.swin_transformer.WindowAttention` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_سوين_ترانسفورمير_نافذة_اتينتيون_فوروارد` | `groundingdino.models.GroundingDINO.backbone.swin_transformer.WindowAttention.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_سوين_ترانسفورمير_نافذة_اعكس` | `groundingdino.models.GroundingDINO.backbone.swin_transformer.window_reverse` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_باكبون_سوين_ترانسفورمير_نافذة_قسّم` | `groundingdino.models.GroundingDINO.backbone.swin_transformer.window_partition` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_بيرتواربير_بيرت_موديل_واربير` | `groundingdino.models.GroundingDINO.bertwarper.BertModelWarper` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_بيرتواربير_بيرت_موديل_واربير_فوروارد` | `groundingdino.models.GroundingDINO.bertwarper.BertModelWarper.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_بيرتواربير_جينيرات_ماسكس_ويث_سبيسيال_توكينس` | `groundingdino.models.GroundingDINO.bertwarper.generate_masks_with_special_tokens` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_بيرتواربير_جينيرات_ماسكس_ويث_سبيسيال_توكينس_اند_ترانسفير_طبّق` | `groundingdino.models.GroundingDINO.bertwarper.generate_masks_with_special_tokens_and_transfer_map` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_بيرتواربير_نص_ينكودير_شيل` | `groundingdino.models.GroundingDINO.bertwarper.TextEncoderShell` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_بيرتواربير_نص_ينكودير_شيل_فوروارد` | `groundingdino.models.GroundingDINO.bertwarper.TextEncoderShell.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_بويلد_ترانسفورمير` | `groundingdino.models.GroundingDINO.transformer.build_transformer` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_ترانسفورمير` | `groundingdino.models.GroundingDINO.transformer.Transformer` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_ترانسفورمير_جلب_فاليد_راتيو` | `groundingdino.models.GroundingDINO.transformer.Transformer.get_valid_ratio` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_ترانسفورمير_ديكودير` | `groundingdino.models.GroundingDINO.transformer.TransformerDecoder` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_ترانسفورمير_ديكودير_فوروارد` | `groundingdino.models.GroundingDINO.transformer.TransformerDecoder.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_ترانسفورمير_فوروارد` | `groundingdino.models.GroundingDINO.transformer.Transformer.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_ترانسفورمير_ينكودير` | `groundingdino.models.GroundingDINO.transformer.TransformerEncoder` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_ترانسفورمير_ينكودير_جلب_ريفيرينك_بوينتس` | `groundingdino.models.GroundingDINO.transformer.TransformerEncoder.get_reference_points` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_ترانسفورمير_ينكودير_فوروارد` | `groundingdino.models.GroundingDINO.transformer.TransformerEncoder.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_ترانسفورمير_ينيت_ريف_بوينتس` | `groundingdino.models.GroundingDINO.transformer.Transformer.init_ref_points` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_ديفورمابل_ترانسفورمير_ديكودير_لير` | `groundingdino.models.GroundingDINO.transformer.DeformableTransformerDecoderLayer` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_ديفورمابل_ترانسفورمير_ديكودير_لير_رم_سيلف_اتن_مودوليس` | `groundingdino.models.GroundingDINO.transformer.DeformableTransformerDecoderLayer.rm_self_attn_modules` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_ديفورمابل_ترانسفورمير_ديكودير_لير_فوروارد` | `groundingdino.models.GroundingDINO.transformer.DeformableTransformerDecoderLayer.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_ديفورمابل_ترانسفورمير_ديكودير_لير_فوروارد_فن` | `groundingdino.models.GroundingDINO.transformer.DeformableTransformerDecoderLayer.forward_ffn` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_ديفورمابل_ترانسفورمير_ديكودير_لير_ويث_بوس_يمبيد` | `groundingdino.models.GroundingDINO.transformer.DeformableTransformerDecoderLayer.with_pos_embed` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_ديفورمابل_ترانسفورمير_ينكودير_لير` | `groundingdino.models.GroundingDINO.transformer.DeformableTransformerEncoderLayer` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_ديفورمابل_ترانسفورمير_ينكودير_لير_فوروارد` | `groundingdino.models.GroundingDINO.transformer.DeformableTransformerEncoderLayer.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_ديفورمابل_ترانسفورمير_ينكودير_لير_فوروارد_فن` | `groundingdino.models.GroundingDINO.transformer.DeformableTransformerEncoderLayer.forward_ffn` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_ديفورمابل_ترانسفورمير_ينكودير_لير_ويث_بوس_يمبيد` | `groundingdino.models.GroundingDINO.transformer.DeformableTransformerEncoderLayer.with_pos_embed` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_فانيلا_ترانسفورمير_ينكودير_لير` | `groundingdino.models.GroundingDINO.transformer_vanilla.TransformerEncoderLayer` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_فانيلا_ترانسفورمير_ينكودير_لير_فوروارد` | `groundingdino.models.GroundingDINO.transformer_vanilla.TransformerEncoderLayer.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_فانيلا_ترانسفورمير_ينكودير_لير_ويث_بوس_يمبيد` | `groundingdino.models.GroundingDINO.transformer_vanilla.TransformerEncoderLayer.with_pos_embed` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_فانيلا_نص_ترانسفورمير` | `groundingdino.models.GroundingDINO.transformer_vanilla.TextTransformer` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_ترانسفورمير_فانيلا_نص_ترانسفورمير_فوروارد` | `groundingdino.models.GroundingDINO.transformer_vanilla.TextTransformer.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_جراوندينجدينو_بويلد_جراوندينجدينو` | `groundingdino.models.GroundingDINO.groundingdino.build_groundingdino` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_جراوندينجدينو_جراوندينج_DINO` | `groundingdino.models.GroundingDINO.groundingdino.GroundingDINO` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_جراوندينجدينو_جراوندينج_DINO_فوروارد` | `groundingdino.models.GroundingDINO.groundingdino.GroundingDINO.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_جراوندينجدينو_جراوندينج_DINO_ينيت_ريف_بوينتس` | `groundingdino.models.GroundingDINO.groundingdino.GroundingDINO.init_ref_points` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_فوس_مودوليس_بي_اتينتيون_بلوك` | `groundingdino.models.GroundingDINO.fuse_modules.BiAttentionBlock` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_فوس_مودوليس_بي_اتينتيون_بلوك_فوروارد` | `groundingdino.models.GroundingDINO.fuse_modules.BiAttentionBlock.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_فوس_مودوليس_بي_مولتي_رأس_اتينتيون` | `groundingdino.models.GroundingDINO.fuse_modules.BiMultiHeadAttention` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_فوس_مودوليس_بي_مولتي_رأس_اتينتيون_فوروارد` | `groundingdino.models.GroundingDINO.fuse_modules.BiMultiHeadAttention.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_فوس_مودوليس_فونك_اتينتيون` | `groundingdino.models.GroundingDINO.fuse_modules.func_attention` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_فوس_مودوليس_فيتور_ريسيزير` | `groundingdino.models.GroundingDINO.fuse_modules.FeatureResizer` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_فوس_مودوليس_فيتور_ريسيزير_فوروارد` | `groundingdino.models.GroundingDINO.fuse_modules.FeatureResizer.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_فوس_مودوليس_ل_1_نورم` | `groundingdino.models.GroundingDINO.fuse_modules.l1norm` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_فوس_مودوليس_ل_2_نورم` | `groundingdino.models.GroundingDINO.fuse_modules.l2norm` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_مس_ديفورم_اتن_إنشاء_دومي_فونك` | `groundingdino.models.GroundingDINO.ms_deform_attn.create_dummy_func` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_مس_ديفورم_اتن_إنشاء_دومي_كلاس` | `groundingdino.models.GroundingDINO.ms_deform_attn.create_dummy_class` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_مس_ديفورم_اتن_مولتي_سكال_ديفورمابل_اتن_بيتورتش` | `groundingdino.models.GroundingDINO.ms_deform_attn.multi_scale_deformable_attn_pytorch` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_مس_ديفورم_اتن_مولتي_سكال_ديفورمابل_اتينتيون` | `groundingdino.models.GroundingDINO.ms_deform_attn.MultiScaleDeformableAttention` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_مس_ديفورم_اتن_مولتي_سكال_ديفورمابل_اتينتيون_فريز_اتينتيون_ويغتس` | `groundingdino.models.GroundingDINO.ms_deform_attn.MultiScaleDeformableAttention.freeze_attention_weights` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_مس_ديفورم_اتن_مولتي_سكال_ديفورمابل_اتينتيون_فريز_سامبلينج_وفسيتس` | `groundingdino.models.GroundingDINO.ms_deform_attn.MultiScaleDeformableAttention.freeze_sampling_offsets` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_مس_ديفورم_اتن_مولتي_سكال_ديفورمابل_اتينتيون_فوروارد` | `groundingdino.models.GroundingDINO.ms_deform_attn.MultiScaleDeformableAttention.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_مس_ديفورم_اتن_مولتي_سكال_ديفورمابل_اتينتيون_ينيت_ويغتس` | `groundingdino.models.GroundingDINO.ms_deform_attn.MultiScaleDeformableAttention.init_weights` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_وتيلس_MLP` | `groundingdino.models.GroundingDINO.utils.MLP` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_وتيلس_MLP_فوروارد` | `groundingdino.models.GroundingDINO.utils.MLP.forward` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_وتيلس_جلب_سين_بوس_يمبيد` | `groundingdino.models.GroundingDINO.utils.get_sine_pos_embed` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_وتيلس_جين_سينيمبيد_فور_بوسيتيون` | `groundingdino.models.GroundingDINO.utils.gen_sineembed_for_position` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_وتيلس_جين_ينكودير_اوتبوت_بروبوسالس` | `groundingdino.models.GroundingDINO.utils.gen_encoder_output_proposals` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_وتيلس_سيجمويد_فوكال_لوس` | `groundingdino.models.GroundingDINO.utils.sigmoid_focal_loss` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_وتيلس_عشوائي_بوكس_بيرتوربير` | `groundingdino.models.GroundingDINO.utils.RandomBoxPerturber` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_وتيلس_كونتراستيف_يمبيد` | `groundingdino.models.GroundingDINO.utils.ContrastiveEmbed` | دالة |
| `جراوندينجدينو_موديلس_جراوندينج_DINO_وتيلس_كونتراستيف_يمبيد_فوروارد` | `groundingdino.models.GroundingDINO.utils.ContrastiveEmbed.forward` | دالة |
| `جراوندينجدينو_موديلس_ريجيستري_ريجيستري` | `groundingdino.models.registry.Registry` | دالة |
| `جراوندينجدينو_موديلس_ريجيستري_ريجيستري_جلب` | `groundingdino.models.registry.Registry.get` | دالة |
| `جراوندينجدينو_موديلس_ريجيستري_ريجيستري_ريجيست_ويث_اسم` | `groundingdino.models.registry.Registry.registe_with_name` | دالة |
| `جراوندينجدينو_موديلس_ريجيستري_ريجيستري_ريجيستير` | `groundingdino.models.registry.Registry.register` | دالة |
| `جراوندينجدينو_وتيل_بوكس_وبس_بوكس_كسيكسي_إلى_كسيوه` | `groundingdino.util.box_ops.box_xyxy_to_cxcywh` | دالة |
| `جراوندينجدينو_وتيل_بوكس_وبس_بوكس_كسيوه_إلى_كسيكسي` | `groundingdino.util.box_ops.box_cxcywh_to_xyxy` | دالة |
| `جراوندينجدينو_وتيل_بوكس_وبس_بوكس_ياو` | `groundingdino.util.box_ops.box_iou` | دالة |
| `جراوندينجدينو_وتيل_بوكس_وبس_بوكس_ياو_بيرويس` | `groundingdino.util.box_ops.box_iou_pairwise` | دالة |
| `جراوندينجدينو_وتيل_بوكس_وبس_جينيراليزيد_بوكس_ياو` | `groundingdino.util.box_ops.generalized_box_iou` | دالة |
| `جراوندينجدينو_وتيل_بوكس_وبس_جينيراليزيد_بوكس_ياو_بيرويس` | `groundingdino.util.box_ops.generalized_box_iou_pairwise` | دالة |
| `جراوندينجدينو_وتيل_بوكس_وبس_ماسكس_إلى_بوكسيس` | `groundingdino.util.box_ops.masks_to_boxes` | دالة |
| `جراوندينجدينو_وتيل_جلب_توكينليزير_جلب_بريترينيد_لانجواج_موديل` | `groundingdino.util.get_tokenlizer.get_pretrained_language_model` | دالة |
| `جراوندينجدينو_وتيل_جلب_توكينليزير_جلب_توكينليزير` | `groundingdino.util.get_tokenlizer.get_tokenlizer` | دالة |
| `جراوندينجدينو_وتيل_سلكونفيج_SL_إعداد` | `groundingdino.util.slconfig.SLConfig` | دالة |
| `جراوندينجدينو_وتيل_سلكونفيج_SL_إعداد_انسخ` | `groundingdino.util.slconfig.SLConfig.copy` | دالة |
| `جراوندينجدينو_وتيل_سلكونفيج_SL_إعداد_ديبكوبي` | `groundingdino.util.slconfig.SLConfig.deepcopy` | دالة |
| `جراوندينجدينو_وتيل_سلكونفيج_SL_إعداد_فرومفيل` | `groundingdino.util.slconfig.SLConfig.fromfile` | دالة |
| `جراوندينجدينو_وتيل_سلكونفيج_SL_إعداد_فرّغ` | `groundingdino.util.slconfig.SLConfig.dump` | دالة |
| `جراوندينجدينو_وتيل_سلكونفيج_SL_إعداد_ميرج_فروم_قاموس` | `groundingdino.util.slconfig.SLConfig.merge_from_dict` | دالة |
| `جراوندينجدينو_وتيل_سلكونفيج_إعداد_قاموس` | `groundingdino.util.slconfig.ConfigDict` | دالة |
| `جراوندينجدينو_وتيل_سلكونفيج_تشيك_ملف_يكسيست` | `groundingdino.util.slconfig.check_file_exist` | دالة |
| `جراوندينجدينو_وتيل_سلكونفيج_قاموس_اكتيون` | `groundingdino.util.slconfig.DictAction` | دالة |
| `جراوندينجدينو_وتيل_سليو_أساس_ملف_هاندلير` | `groundingdino.util.slio.BaseFileHandler` | دالة |
| `جراوندينجدينو_وتيل_سليو_أساس_ملف_هاندلير_حمّل_فروم_فيليوبج` | `groundingdino.util.slio.BaseFileHandler.load_from_fileobj` | دالة |
| `جراوندينجدينو_وتيل_سليو_أساس_ملف_هاندلير_حمّل_فروم_مسار` | `groundingdino.util.slio.BaseFileHandler.load_from_path` | دالة |
| `جراوندينجدينو_وتيل_سليو_أساس_ملف_هاندلير_فرّغ_إلى_فيليوبج` | `groundingdino.util.slio.BaseFileHandler.dump_to_fileobj` | دالة |
| `جراوندينجدينو_وتيل_سليو_أساس_ملف_هاندلير_فرّغ_إلى_مسار` | `groundingdino.util.slio.BaseFileHandler.dump_to_path` | دالة |
| `جراوندينجدينو_وتيل_سليو_أساس_ملف_هاندلير_فرّغ_إلى_نص` | `groundingdino.util.slio.BaseFileHandler.dump_to_str` | دالة |
| `جراوندينجدينو_وتيل_سليو_بيكل_هاندلير` | `groundingdino.util.slio.PickleHandler` | دالة |
| `جراوندينجدينو_وتيل_سليو_بيكل_هاندلير_حمّل_فروم_فيليوبج` | `groundingdino.util.slio.PickleHandler.load_from_fileobj` | دالة |
| `جراوندينجدينو_وتيل_سليو_بيكل_هاندلير_حمّل_فروم_مسار` | `groundingdino.util.slio.PickleHandler.load_from_path` | دالة |
| `جراوندينجدينو_وتيل_سليو_بيكل_هاندلير_فرّغ_إلى_فيليوبج` | `groundingdino.util.slio.PickleHandler.dump_to_fileobj` | دالة |
| `جراوندينجدينو_وتيل_سليو_بيكل_هاندلير_فرّغ_إلى_مسار` | `groundingdino.util.slio.PickleHandler.dump_to_path` | دالة |
| `جراوندينجدينو_وتيل_سليو_بيكل_هاندلير_فرّغ_إلى_نص` | `groundingdino.util.slio.PickleHandler.dump_to_str` | دالة |
| `جراوندينجدينو_وتيل_سليو_جسون_هاندلير` | `groundingdino.util.slio.JsonHandler` | دالة |
| `جراوندينجدينو_وتيل_سليو_جسون_هاندلير_حمّل_فروم_فيليوبج` | `groundingdino.util.slio.JsonHandler.load_from_fileobj` | دالة |
| `جراوندينجدينو_وتيل_سليو_جسون_هاندلير_فرّغ_إلى_فيليوبج` | `groundingdino.util.slio.JsonHandler.dump_to_fileobj` | دالة |
| `جراوندينجدينو_وتيل_سليو_جسون_هاندلير_فرّغ_إلى_نص` | `groundingdino.util.slio.JsonHandler.dump_to_str` | دالة |
| `جراوندينجدينو_وتيل_سليو_سلدومب` | `groundingdino.util.slio.sldump` | دالة |
| `جراوندينجدينو_وتيل_سليو_سلود` | `groundingdino.util.slio.slload` | دالة |
| `جراوندينجدينو_وتيل_سليو_هل_نص` | `groundingdino.util.slio.is_str` | دالة |
| `جراوندينجدينو_وتيل_سليو_يامل_هاندلير` | `groundingdino.util.slio.YamlHandler` | دالة |
| `جراوندينجدينو_وتيل_سليو_يامل_هاندلير_حمّل_فروم_فيليوبج` | `groundingdino.util.slio.YamlHandler.load_from_fileobj` | دالة |
| `جراوندينجدينو_وتيل_سليو_يامل_هاندلير_فرّغ_إلى_فيليوبج` | `groundingdino.util.slio.YamlHandler.dump_to_fileobj` | دالة |
| `جراوندينجدينو_وتيل_سليو_يامل_هاندلير_فرّغ_إلى_نص` | `groundingdino.util.slio.YamlHandler.dump_to_str` | دالة |
| `جراوندينجدينو_وتيل_فل_وتيلس_إنشاء_بوسيتيف_طبّق_فروم_سبان` | `groundingdino.util.vl_utils.create_positive_map_from_span` | دالة |
| `جراوندينجدينو_وتيل_فل_وتيلس_بويلد_كابتيونس_اند_توكين_سبان` | `groundingdino.util.vl_utils.build_captions_and_token_span` | دالة |
| `جراوندينجدينو_وتيل_فل_وتيلس_بويلد_يد_2_بوسبان_اند_كابتيون` | `groundingdino.util.vl_utils.build_id2posspan_and_caption` | دالة |
| `جراوندينجدينو_وتيل_فيسواليزير_COCO_فيسواليزير` | `groundingdino.util.visualizer.COCOVisualizer` | دالة |
| `جراوندينجدينو_وتيل_فيسواليزير_COCO_فيسواليزير_ادتجت` | `groundingdino.util.visualizer.COCOVisualizer.addtgt` | دالة |
| `جراوندينجدينو_وتيل_فيسواليزير_COCO_فيسواليزير_شو_انس` | `groundingdino.util.visualizer.COCOVisualizer.showAnns` | دالة |
| `جراوندينجدينو_وتيل_فيسواليزير_COCO_فيسواليزير_فيسواليز` | `groundingdino.util.visualizer.COCOVisualizer.visualize` | دالة |
| `جراوندينجدينو_وتيل_فيسواليزير_رينبو_نص` | `groundingdino.util.visualizer.rainbow_text` | دالة |
| `جراوندينجدينو_وتيل_فيسواليزير_رينورم` | `groundingdino.util.visualizer.renorm` | دالة |
| `جراوندينجدينو_وتيل_فيسواليزير_كولور_طبّق` | `groundingdino.util.visualizer.ColorMap` | دالة |
| `جراوندينجدينو_وتيل_ميسك_اكوراسي` | `groundingdino.util.misc.accuracy` | دالة |
| `جراوندينجدينو_وتيل_ميسك_اكوراسي_ونيهوت` | `groundingdino.util.misc.accuracy_onehot` | دالة |
| `جراوندينجدينو_وتيل_ميسك_جلب_رانك` | `groundingdino.util.misc.get_rank` | دالة |
| `جراوندينجدينو_وتيل_ميسك_جلب_شا` | `groundingdino.util.misc.get_sha` | دالة |
| `جراوندينجدينو_وتيل_ميسك_جلب_ورلد_حجم` | `groundingdino.util.misc.get_world_size` | دالة |
| `جراوندينجدينو_وتيل_ميسك_ريدوك_قاموس` | `groundingdino.util.misc.reduce_dict` | دالة |
| `جراوندينجدينو_وتيل_ميسك_ساف_عند_ماستير` | `groundingdino.util.misc.save_on_master` | دالة |
| `جراوندينجدينو_وتيل_ميسك_سموثيد_قيمة` | `groundingdino.util.misc.SmoothedValue` | دالة |
| `جراوندينجدينو_وتيل_ميسك_سموثيد_قيمة_حدّث` | `groundingdino.util.misc.SmoothedValue.update` | دالة |
| `جراوندينجدينو_وتيل_ميسك_سموثيد_قيمة_سينتشرونيز_بيتوين_بروسيسيس` | `groundingdino.util.misc.SmoothedValue.synchronize_between_processes` | دالة |
| `جراوندينجدينو_وتيل_ميسك_سيتوب_فور_ديستريبوتيد` | `groundingdino.util.misc.setup_for_distributed` | دالة |
| `جراوندينجدينو_وتيل_ميسك_كل_جاثير` | `groundingdino.util.misc.all_gather` | دالة |
| `جراوندينجدينو_وتيل_ميسك_كل_جاثير_كبو` | `groundingdino.util.misc.all_gather_cpu` | دالة |
| `جراوندينجدينو_وتيل_ميسك_كلين_حالة_قاموس` | `groundingdino.util.misc.clean_state_dict` | دالة |
| `جراوندينجدينو_وتيل_ميسك_كولات_فن` | `groundingdino.util.misc.collate_fn` | دالة |
| `جراوندينجدينو_وتيل_ميسك_كولور_سيس` | `groundingdino.util.misc.color_sys` | دالة |
| `جراوندينجدينو_وتيل_ميسك_متري_لوجير` | `groundingdino.util.misc.MetricLogger` | دالة |
| `جراوندينجدينو_وتيل_ميسك_متري_لوجير_أضف_ميتير` | `groundingdino.util.misc.MetricLogger.add_meter` | دالة |
| `جراوندينجدينو_وتيل_ميسك_متري_لوجير_حدّث` | `groundingdino.util.misc.MetricLogger.update` | دالة |
| `جراوندينجدينو_وتيل_ميسك_متري_لوجير_سجل_يفيري` | `groundingdino.util.misc.MetricLogger.log_every` | دالة |
| `جراوندينجدينو_وتيل_ميسك_متري_لوجير_سينتشرونيز_بيتوين_بروسيسيس` | `groundingdino.util.misc.MetricLogger.synchronize_between_processes` | دالة |
| `جراوندينجدينو_وتيل_ميسك_نيستيد_تينسور` | `groundingdino.util.misc.NestedTensor` | دالة |
| `جراوندينجدينو_وتيل_ميسك_نيستيد_تينسور_إلى` | `groundingdino.util.misc.NestedTensor.to` | دالة |
| `جراوندينجدينو_وتيل_ميسك_نيستيد_تينسور_إلى_يمج_قائمة` | `groundingdino.util.misc.NestedTensor.to_img_list` | دالة |
| `جراوندينجدينو_وتيل_ميسك_نيستيد_تينسور_إلى_يمج_قائمة_سينجل` | `groundingdino.util.misc.NestedTensor.to_img_list_single` | دالة |
| `جراوندينجدينو_وتيل_ميسك_نيستيد_تينسور_ديكومبوس` | `groundingdino.util.misc.NestedTensor.decompose` | دالة |
| `جراوندينجدينو_وتيل_ميسك_نيستيد_تينسور_فروم_تينسور_قائمة` | `groundingdino.util.misc.nested_tensor_from_tensor_list` | دالة |
| `جراوندينجدينو_وتيل_ميسك_نيستيد_تينسور_يمجسيز` | `groundingdino.util.misc.NestedTensor.imgsize` | دالة |
| `جراوندينجدينو_وتيل_ميسك_هل_ديست_افيل_اند_ينيتياليزيد` | `groundingdino.util.misc.is_dist_avail_and_initialized` | دالة |
| `جراوندينجدينو_وتيل_ميسك_هل_مين_بروسيس` | `groundingdino.util.misc.is_main_process` | دالة |
| `جراوندينجدينو_وتيل_ميسك_ينتيربولات` | `groundingdino.util.misc.interpolate` | دالة |
| `جراوندينجدينو_وتيل_ميسك_ينفيرس_سيجمويد` | `groundingdino.util.misc.inverse_sigmoid` | دالة |
| `جراوندينجدينو_وتيل_ميسك_ينيت_ديستريبوتيد_نمط` | `groundingdino.util.misc.init_distributed_mode` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_APOP_ميتير` | `groundingdino.util.utils.APOPMeter` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_APOP_ميتير_حدّث` | `groundingdino.util.utils.APOPMeter.update` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_APOP_ميتير_حدّث_كم` | `groundingdino.util.utils.APOPMeter.update_cm` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_إلى_ديفيك` | `groundingdino.util.utils.to_device` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_بيست_متري_سينجل` | `groundingdino.util.utils.BestMetricSingle` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_بيست_متري_سينجل_حدّث` | `groundingdino.util.utils.BestMetricSingle.update` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_بيست_متري_سينجل_سوماري` | `groundingdino.util.utils.BestMetricSingle.summary` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_بيست_متري_سينجل_يسبيتير` | `groundingdino.util.utils.BestMetricSingle.isbetter` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_بيست_متري_هولدير` | `groundingdino.util.utils.BestMetricHolder` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_بيست_متري_هولدير_حدّث` | `groundingdino.util.utils.BestMetricHolder.update` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_بيست_متري_هولدير_سوماري` | `groundingdino.util.utils.BestMetricHolder.summary` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_تارجيتس_إلى` | `groundingdino.util.utils.targets_to` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_جلب_جاوسيان_متوسط` | `groundingdino.util.utils.get_gaussian_mean` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_جلب_راو_قاموس` | `groundingdino.util.utils.get_raw_dict` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_جلب_فراسيس_فروم_بوسماب` | `groundingdino.util.utils.get_phrases_from_posmap` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_جلب_يكسبيكتيد_بوينتس_فروم_طبّق` | `groundingdino.util.utils.get_expected_points_from_map` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_جلب_يمبيدير` | `groundingdino.util.utils.get_embedder` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_حالة_تينسورس` | `groundingdino.util.utils.stat_tensors` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_رينورم` | `groundingdino.util.utils.renorm` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_سلبرينت` | `groundingdino.util.utils.slprint` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_عشوائي_بوكسيس` | `groundingdino.util.utils.random_boxes` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_كلين_حالة_قاموس` | `groundingdino.util.utils.clean_state_dict` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_كوكو_كلاس_مابير` | `groundingdino.util.utils.CocoClassMapper` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_كوكو_كلاس_مابير_كومباكت_2_وريجين` | `groundingdino.util.utils.CocoClassMapper.compact2origin` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_كوكو_كلاس_مابير_وريجين_2_كومباكت` | `groundingdino.util.utils.CocoClassMapper.origin2compact` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_موديل_يما` | `groundingdino.util.utils.ModelEma` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_موديل_يما_حدّث` | `groundingdino.util.utils.ModelEma.update` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_موديل_يما_ضبط` | `groundingdino.util.utils.ModelEma.set` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_نيك_ريبر` | `groundingdino.util.utils.NiceRepr` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_يمبيدير` | `groundingdino.util.utils.Embedder` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_يمبيدير_إنشاء_يمبيدينج_فن` | `groundingdino.util.utils.Embedder.create_embedding_fn` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_يمبيدير_يمبيد` | `groundingdino.util.utils.Embedder.embed` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_ينسور_رنج` | `groundingdino.util.utils.ensure_rng` | دالة |
| `جراوندينجدينو_وتيل_وتيلس_ينفيرس_سيجمويد` | `groundingdino.util.utils.inverse_sigmoid` | دالة |
| `جراوندينجدينو_وتيل_وقت_كاونتير_متوسط_ميتير` | `groundingdino.util.time_counter.AverageMeter` | دالة |
| `جراوندينجدينو_وتيل_وقت_كاونتير_متوسط_ميتير_حدّث` | `groundingdino.util.time_counter.AverageMeter.update` | دالة |
| `جراوندينجدينو_وتيل_وقت_كاونتير_متوسط_ميتير_ريسيت` | `groundingdino.util.time_counter.AverageMeter.reset` | دالة |
| `جراوندينجدينو_وتيل_وقت_كاونتير_وقت_كاونتير` | `groundingdino.util.time_counter.TimeCounter` | دالة |
| `جراوندينجدينو_وتيل_وقت_كاونتير_وقت_كاونتير_امسح` | `groundingdino.util.time_counter.TimeCounter.clear` | دالة |
| `جراوندينجدينو_وتيل_وقت_كاونتير_وقت_كاونتير_تيميت` | `groundingdino.util.time_counter.TimeCounter.timeit` | دالة |
| `جراوندينجدينو_وتيل_وقت_كاونتير_وقت_هولدير` | `groundingdino.util.time_counter.TimeHolder` | دالة |
| `جراوندينجدينو_وتيل_وقت_كاونتير_وقت_هولدير_حدّث` | `groundingdino.util.time_counter.TimeHolder.update` | دالة |
| `جراوندينجدينو_وتيل_وقت_كاونتير_وقت_هولدير_فينال_ريس` | `groundingdino.util.time_counter.TimeHolder.final_res` | دالة |
| `جراوندينجدينو_وتيل_ينفيرينك_انوتات` | `groundingdino.util.inference.annotate` | دالة |
| `جراوندينجدينو_وتيل_ينفيرينك_بريبروسيس_كابتيون` | `groundingdino.util.inference.preprocess_caption` | دالة |
| `جراوندينجدينو_وتيل_ينفيرينك_بريديكت` | `groundingdino.util.inference.predict` | دالة |
| `جراوندينجدينو_وتيل_ينفيرينك_حمّل_موديل` | `groundingdino.util.inference.load_model` | دالة |
| `جراوندينجدينو_وتيل_ينفيرينك_حمّل_يماج` | `groundingdino.util.inference.load_image` | دالة |
| `جراوندينجدينو_وتيل_ينفيرينك_موديل` | `groundingdino.util.inference.Model` | دالة |
| `جراوندينجدينو_وتيل_ينفيرينك_موديل_بريبروسيس_يماج` | `groundingdino.util.inference.Model.preprocess_image` | دالة |
| `جراوندينجدينو_وتيل_ينفيرينك_موديل_بريديكت_ويث_كابتيون` | `groundingdino.util.inference.Model.predict_with_caption` | دالة |
| `جراوندينجدينو_وتيل_ينفيرينك_موديل_بريديكت_ويث_كلاسيس` | `groundingdino.util.inference.Model.predict_with_classes` | دالة |
| `جراوندينجدينو_وتيل_ينفيرينك_موديل_بوست_بروسيس_نتيجة` | `groundingdino.util.inference.Model.post_process_result` | دالة |
| `جراوندينجدينو_وتيل_ينفيرينك_موديل_فراسيس_2_كلاسيس` | `groundingdino.util.inference.Model.phrases2classes` | دالة |
| `جراوندينجدينو_وتيل_سلكونفيج_BASE_KEY` | `groundingdino.util.slconfig.BASE_KEY` | ثابت |
| `جراوندينجدينو_وتيل_سلكونفيج_احذف_KEY` | `groundingdino.util.slconfig.DELETE_KEY` | ثابت |
